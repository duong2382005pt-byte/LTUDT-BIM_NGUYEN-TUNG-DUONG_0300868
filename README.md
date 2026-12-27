# LTUDT-BIM_NGUYEN-TUNG-DUONG_0300868 - Consolidated source code

Branch `main` contains all code merged from the exercise branches. Each branch lives in its own
folder to avoid filename collisions (`Class1.cs`, `Program.cs`, ...).

## Structure

- `LTUDTBIM/` - your Revit external command (`C001_GetParameters`, lists Wall parameters),
  taken from branch `17_11_2026`.
- `Exercises/` - source code of the 10 exercise branches (original names and structure kept).

| Branch | Folder in main | Files |
|---|---|---:|
| `17_11_2026` | `LTUDTBIM/` | 5 |
| `03/11/2026` | `Exercises/03_11_2026/` | 10 |
| `06/11/2026` | `Exercises/06_11_2026/` | 6 |
| `08/12` | `Exercises/08_12/` | 8 |
| `17/11_VD1` | `Exercises/17_11_VD1/` | 6 |
| `17/11_VD2` | `Exercises/17_11_VD2/` | 6 |
| `20/11_VD2` | `Exercises/20_11_VD2/` | 8 |
| `20/11_vd3` | `Exercises/20_11_vd3/` | 8 |
| `20/11` | `Exercises/20_11/` | 6 |
| `30/10/2026` | `Exercises/30_10_2026/` | 9 |
| `master` | `Exercises/master/` | 9 |

## Notes

- Some branch pairs have identical content because they point to the same commit in the sample repo:
  `30/10/2026` = `master`, `17/11_VD1` = `20/11`, `20/11_VD2` = `20/11_vd3`.
- Revit projects require `RevitAPI.dll` / `RevitAPIUI.dll` (Revit 2025) to build;
  `LTUDTBIM/LTUDTBIM/LTUDTBIM.csproj` points to `C:\Program Files\Autodesk\Revit 2025\`.
- To read a specific exercise, open the files inside the matching folder in the table above.
