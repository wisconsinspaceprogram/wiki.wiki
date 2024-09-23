# Onshape background & why we use it
Onshape utilizes web-based CAD, and offers a number of benefits over traditional software:
- Hardware requirements (e.g. macOS/Linux, Windows versions)
- Versioning (e.g. can't open 2024 solidworks part in 2023 solidworks)
- Collaborative files
- Easy version history and control
- Onshape sponsors student orgs, giving WISP enterprise features

# Recommendations

## General
- Google Chrome is recommended browser; Safari and others may have worse performance.
- Stable internet connection; Onshape doesn't need fast internet but might slow down if yours is flaky.

## Project Structure
Try to follow this structure when you create and work on WISP parts and assemblies so that we can try to keep things consistent.

- 📁 Project Folder
  - 📁 Subteam Folder
    - 📄 Main Document:
      - Assembly
      - Sub-assemblies
      - Part Studios
        - Main part
        - Parts directly attached to main part
      - Simulation results
  - 📁 Subteam Folder
    - 📄 Main Document
  - 📄 Project Document
    - Assembly of sub-assemblies
    - Simulation results

### Part studios vs assemblies
See [this discussion](https://forum.onshape.com/discussion/471/when-to-use-an-assembly-over-a-part-studio) with their explanation.

Simply put, any group of <10 or so parts that you intend to stay together as one piece should probably be a part studio, because it's made for referencing geometry (instead of mating features like mate connectors) and avoids having a boat load of single-part tabs.

Example: Nozzle
![image](https://github.com/user-attachments/assets/08bf5088-5422-41b9-9366-548df170f457)

This is a part studio for a nozzle. The throat insert for the nozzle is intended to sit within the nozzle (as well as the spring part) and not be removed during use. Since we'll never have these parts separate in an assembly, it makes more sense to model them together in a single part studio where they are easily referenced. Then, they can be inserted into an assembly, either as individual parts or as a fixed body.

### Parametric modeling
CAD models should be modeled parametrically where applicable, e.g. if all of the bulkheads of a rocket share the same OD (such as the ID of the airframe), then they should all use a diameter variable. Note that variable studios can be imported from other documents if they are versioned. See https://cad.onshape.com/help/Content/variable_studio.htm for more information.
