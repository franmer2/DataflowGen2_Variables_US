# One Dataflow Gen2, three environments: drive source, logic and destination with Fabric variable libraries

*Step-by-step guide: Dataflow Gen2 (CI/CD), variable libraries and Microsoft Fabric deployment pipelines*

---

## The problem

You build a Dataflow Gen2 in a **Dev** workspace. It reads from a Lakehouse and writes to a Warehouse. You deploy it to **Test**, then **Prod**, with a Fabric deployment pipeline... and it keeps reading from and writing to **Dev**.

That's expected: by default, Dataflow Gen2 creates **absolute references** to Fabric items (Lakehouses, Warehouses), meaning hard-coded workspace and item GUIDs. And deployment rules can't change a dataflow's logic.

**The solution in this guide:** a **variable library** in each workspace, with one active value set per stage (Dev, Test, Prod). The dataflow reads its variables at the start of every run. The result: **the same dataflow definition, deployed without any change**, reads its own source, applies its own logic and writes to its own destination at every stage.

---

## What you will build

| Stage | Workspace | Source read | Filter applied | Destination written |
|---|---|---|---|---|
| Development | DF-Demo-Dev | LH_Source (Dev) | Territory = Québec | WH_Cible (Dev) |
| Test | DF-Demo-Test | LH_Source (Test) | Territory = Ontario | WH_Cible (Test) |
| Production | DF-Demo-Prod | LH_Source (Prod) | Territory = Atlantique | WH_Cible (Prod) |

Every row written carries an **Environnement** column (DEV, TEST or PROD): visible proof that the right configuration was used.

![Pipeline](01.png)

---

## Prerequisites

- A Fabric capacity and Admin or Member rights on three workspaces.
- Variable libraries enabled for your organization.
- A **Dataflow Gen2 with CI/CD** (the default for any new Dataflow Gen2). Variable integration is only available for this type of dataflow.
- A dataset with a territory column. We used a `dimension_city` table with the Wide World Importers schema (62 Canadian cities, `SalesTerritory` column). The Fabric Wide World Importers sample works too.

---

## Step 1: Prepare the reference data (once)

To avoid copying the data into every environment:

1. Create a workspace **outside the pipeline**, for example `DF-Demo-Data`, with a Lakehouse called `LH_Reference`.
2. Load your `dimension_city` table into it (CSV file, then *Load to table*).
3. In the Dev workspace, create a Lakehouse called `LH_Source` and add a **OneLake shortcut** named `dimension_city` that points to the table in `LH_Reference`.

💡 Keep all workspaces in the **same Fabric region**.

![DEV](02.png)

---

## Step 2: Create the target and deploy storage first

1. In Dev, create a Warehouse called `WH_Cible`.
2. In the deployment pipeline, deploy **only LH_Source and WH_Cible** from Dev to Test, then from Test to Prod.

**Why this order?** The Test and Prod items must exist before you can record their identifiers (GUIDs) and fill in the variable library.

3. In Test and Prod, check that the `dimension_city` shortcut in LH_Source still points to LH_Reference.

💡 Use **neutral names** (`LH_Source`, not `LH_Dev_Source`): the same name will exist at every stage.

![alt text](03.png)

---

## Step 3: Collect the identifiers

Open each item. The GUIDs are in the URL: after `/groups/` for the workspace, then after the item type for the Lakehouse or Warehouse.

| Identifier | Dev | Test | Prod |
|---|---|---|---|
| Workspace ID | ... | ... | ... |
| LH_Source ID | ... | ... | ... |
| WH_Cible ID | ... | ... | ... |

---

## Step 4: Create the variable library

In the Dev workspace: **New item, then Variable library**, named `VL_Config`.

1. Create five variables (type **String**):

| Variable | Default (Dev) | Test | Prod |
|---|---|---|---|
| WorkspaceId | Dev workspace GUID | Test workspace GUID | Prod workspace GUID |
| LakehouseId | Dev LH_Source GUID | Test LH_Source GUID | Prod LH_Source GUID |
| WarehouseId | Dev WH_Cible GUID | Test WH_Cible GUID | Prod WH_Cible GUID |
| Territory | Québec | Ontario | Atlantique |
| Environnement | DEV | TEST | PROD |

2. The **Default** set is used for Dev. Add two alternative sets with **Add value set**: `Test` and `Prod`.
3. Save.

💡 Make sure every GUID is **complete** (36 characters). A truncated GUID raises no warning and only breaks at run time.

![alt text](04.png)

---

## Step 5: Create the dataflow and its variable queries

1. In Dev, create a **Dataflow Gen2** named `DF_City`.
2. For each variable, create a **blank query** (*Get data, then Blank query*), rename it to exactly match the variable name, and paste:

```m
Variable.ValueOrDefault("$(/**/VL_Config/WorkspaceId)", "<full Dev workspace GUID>")
```

Repeat for `LakehouseId`, `WarehouseId`, `Territory` and `Environnement`.

**How to read this line:**
- `/**/` means the current workspace: the dataflow reads the library in **its own workspace**, so the Test library once it is deployed to Test;
- `VL_Config/WorkspaceId` is the library and the variable;
- the second argument is the fallback value, used when the variable can't be found. The Power Query editor shows this value during authoring.

⚠️ **Turn off staging on every variable query** (right-click, then clear *Enable staging*). The query name switches to *italics*. Otherwise, the value becomes a loaded table, and the run fails with an error like:
`The key didn't match any rows in the table... Key = [lakehouseId = Table.FromRecords({})]`

![alt text](05.png)

---

## Step 6: A variable-driven source

Connect to LH_Source with the Lakehouse connector, select `dimension_city`, then open the **Advanced editor** and replace the GUIDs with the variable queries:

```m
let
    Source = Lakehouse.Contents(null),
    Navigation = Source{[workspaceId = WorkspaceId]}[Data],
    #"Navigation 1" = Navigation{[lakehouseId = LakehouseId]}[Data],
    #"Navigation 2" = #"Navigation 1"{[Id = "dimension_city", ItemKind = "Table"]}[Data],
    #"Filtered rows" = Table.SelectRows(#"Navigation 2", each [SalesTerritory] = Territory),
    #"Removed columns" = Table.RemoveColumns(#"Filtered rows", {"ValidFrom", "ValidTo", "LineageKey"}),
    #"Added env" = Table.AddColumn(#"Removed columns", "Environnement", each Environnement, type text)
in
    #"Added env"
```

Three things are driven by variables in this query:
- **the source** (`WorkspaceId`, `LakehouseId`);
- **the logic** (the `Territory` filter);
- **a marker** (the `Environnement` column).

💡 Query names are **case-sensitive**: `WorkspaceId` is not `WorkspaceID`.

![alt text](06.png)

---

## Step 7: A variable-driven destination (the least visible step)

1. First set up the destination the usual way: **Add data destination, then Warehouse**, select `WH_Cible`, new table `dimension_city`, **Replace** method.
2. Switch to **Diagram view**. On the query card, select the **destination icon**, then **Advanced editor**.

⚠️ This option **only appears in Diagram view**. It isn't in the destination wizard or in the query list.

3. Replace the references with the variables:

```m
let
    Pattern = Fabric.Warehouse([HierarchicalNavigation = true, CreateNavigationProperties = false]),
    Navigation_1 = Pattern{[workspaceId = WorkspaceId]}[Data],
    Navigation_2 = Navigation_1{[warehouseId = WarehouseId]}[Data],
    Navigation_3 = Navigation_2{[Schema = "dbo"]}[Data],
    TableNavigation = Navigation_3{[Name = "dimension_city"]}?[Data]?
in
    TableNavigation
```

💡 After an advanced edit, the destination wizard can no longer modify this script. Finish your settings (table, method, mapping) **first**.

![alt text](07.png)

---

## Step 8: Run and validate in Dev

**Save & run**, then in the WH_Cible (Dev) SQL endpoint:

```sql
SELECT Environnement, SalesTerritory, COUNT(*) AS NbVilles
FROM dbo.dimension_city
GROUP BY Environnement, SalesTerritory;
```

Result with our dataset: **DEV | Québec | 14**.

💡 Save this query (*Save as*) so you can rerun it at every stage.

![alt text](08.png)

![alt text](09.png)

---

## Step 9: Deploy to Test, then to Prod

1. In the pipeline, deploy **VL_Config** and **DF_City** from Dev to Test.
2. In DF-Demo-Test, open VL_Config, select **...** and **Set as active** on the **Test** set, then save.

⚠️ The active set is a **workspace-level setting**: a deployment doesn't overwrite it. You must activate it manually the first time in each stage.

3. Refresh DF_City in Test and run the SQL query. Result: **TEST | Ontario | 12**.
4. Repeat from Test to Prod with the **Prod** set. Result: **PROD | Atlantique | 10**.

🔎 **Isolation check:** rerun the query in WH_Cible (Dev). It should still show only **DEV | Québec | 14**.

![alt text](10-1.png)

![alt text](11.png)

---

## Pitfalls we ran into

| Symptom | Cause | Fix |
|---|---|---|
| Error "Key didn't match any rows… Table.FromRecords({})" | Staging enabled on a variable query | Clear *Enable staging* (name in italics) |
| Can't find the destination Advanced editor | The option only exists in Diagram view | Diagram view, destination icon, Advanced editor |
| Works at design time, fails at run time | Fallback GUID truncated or copied from an example | Paste the full GUIDs |
| Test still writes to Dev | Value set not activated in the target workspace | *Set as active* in each workspace after the first deployment |
| A variable seems to be ignored | Query name with different casing | Match the names exactly |

🔐 **Security best practice:** a fallback value that points to Dev could, if something goes wrong, make Prod read from or write to Dev. For production use, consider `Variable.Value` (with no fallback value, the run fails outright). Also limit write permissions on the variable library.

---

## Limitations to know

- The variable library must be **in the same workspace** as the dataflow.
- Supported types: Boolean, DateTime, GUID, Integer, Number and String only.
- Variables **don't change connections** or the destination **schema mapping**.
- Values are read **at the start of the run**; changes made during a run have no effect.
- Lineage doesn't show the link between the dataflow and the library.
- Deployment rules don't change the dataflow's connections or logic.

---

## Going further

- **Relative references:** for items in the same workspace, the *(Current Workspace)* node of the Fabric connectors avoids GUIDs. It's simpler, but less flexible for business logic.
- **Parameterized dataflows:** public parameters passed by a Dataflow activity in a Fabric pipeline or through the REST API.
- **Orchestration:** schedule DF_City at each stage with a Fabric pipeline.

---

## Glossary

| Term | Definition |
|---|---|
| Dataflow Gen2 (CI/CD) | Fabric Power Query dataflow with Git and deployment pipeline support |
| Deployment pipeline | Fabric tool that moves items between workspaces (Dev, Test, Prod) |
| Variable library | Fabric item that centralizes configuration values at the workspace level |
| Value set | Alternative set of values for the variables; only one is active per workspace |
| Fallback value | Second argument of `Variable.ValueOrDefault`, used when the variable can't be found |
| Staging | Intermediate load of a query into Fabric storage before the destination |
| OneLake shortcut | Pointer to data stored elsewhere, without copying it |
| Absolute reference | Reference to an item by its workspace and item GUIDs |
| Relative reference | Reference to an item by its name in the current workspace |

---

## References

- CI/CD and ALM solution architectures for Dataflow Gen2: https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-cicd-alm-solution-architecture
- Variable references in a Dataflow (tutorial): https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-variable-references
- Use Fabric variable libraries in Dataflow Gen2: https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-variable-library-integration
- Dataflow Gen2 with CI/CD and Git integration: https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-cicd-and-git-integration
- Get started with variable libraries: https://learn.microsoft.com/en-us/fabric/cicd/variable-library/get-started-variable-libraries
- Value sets in variable libraries: https://learn.microsoft.com/en-us/fabric/cicd/variable-library/value-sets
- Tutorial: Use variable libraries: https://learn.microsoft.com/en-us/fabric/cicd/variable-library/tutorial-variable-library

---

*Have you set up this pattern yourself? Share your feedback in the comments.*

#MicrosoftFabric #DataFactory #DataflowGen2 #CICD #DataOps #PowerQuery
