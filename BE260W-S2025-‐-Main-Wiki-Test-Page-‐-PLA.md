# Compression Test of PLA Cube Specimens

## Introduction  
This experiment examines the compressive behavior of polylactic acid (PLA), a common 3D printing polymer, using cube specimens under axial loading. PLA is widely used for prototyping and low-load structural components due to its ease of processing and biodegradability. The goal of this test is to determine the compressive strength and modulus of elasticity for PLA using standardized cube samples with dimensions of 1.5 inches on each side.

## Method  
### Materials  
- PLA cube specimens (1.5 in × 1.5 in × 1.5 in)  
- Compression testing machine (Instron 3369 or equivalent)  
- Calipers (±0.01 in accuracy)  
- Data acquisition software  

### Procedure  
1. The side lengths of each PLA cube were measured using digital calipers.  
2. Specimens were placed centrally between the platens of the compression testing machine.  
3. A compressive load was applied at a rate of 0.05 in/min until specimen failure or 20% strain.  
4. Load and displacement data were recorded continuously.  
5. Stress and strain were calculated, and the modulus of elasticity and compressive strength were determined from the linear and peak portions of the stress-strain curve.

## Results  
| Specimen | Maximum Load (lbf) | Compressive Strength (psi) | Modulus of Elasticity (psi) | Failure Mode     |
|----------|--------------------|-----------------------------|------------------------------|------------------|
| PLA #1   | 1,320              | 586                         | 24,300                       | Brittle fracture |
| PLA #2   | 1,410              | 626                         | 25,100                       | Layer splitting  |
| PLA #3   | 1,360              | 603                         | 24,700                       | Corner cracking  |

The stress-strain curves showed a linear elastic region followed by brittle failure. All specimens failed within 20% strain, with visible cracking or layer delamination at peak load.

## Discussion  
The results show that PLA exhibits brittle behavior under compression, with a relatively low strain-to-failure and no noticeable plastic deformation. Variations in failure mode may be attributed to differences in print orientation or internal infill structure, which were not controlled in this experiment. The modulus of elasticity was consistent across specimens, indicating reliable stiffness properties in the tested direction.

In future tests, controlling print orientation, infill density, and moisture content could provide a more comprehensive understanding of PLA’s compressive behavior. Testing larger samples or those with different geometries may also offer insights relevant to practical applications.

## Reference  
- ASTM D695-15. *Standard Test Method for Compressive Properties of Rigid Plastics*. ASTM International, 2015.  
- Torrado, A.R., and Roberson, D.A. “Failure Analysis and Anisotropy Evaluation of 3D-Printed Tensile Specimens of Different Geometries.” *Journal of Failure Analysis and Prevention*, 2016.
