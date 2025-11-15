Fill is a tool that do Flood Fill from pointed pixel.

<img width="294" height="124" alt="image" src="https://github.com/user-attachments/assets/27abb41f-1cdf-4db1-bf1f-a27ceff3a7e1" />

## Properties

### Threshold
Determines threshold of Flood Fill.

#### Calculation
* `target`=color of candidate pixel / `color`=paiting color
* `dR` = |`color.R` - `target.R`|
* `dG` = |`color.G` - `target.G`|
* `dB` = |`color.B` - `target.B`|
* if `dR`<=`threshold` and `dG`<=`threshold` and `dB`<=`threshold`, stop painting to target pixel.\
  otherwise, continue to paint.

  <img width="184" height="176" alt="new project" src="https://github.com/user-attachments/assets/382297c9-0bf4-4010-9be8-99c71e71e907" />
