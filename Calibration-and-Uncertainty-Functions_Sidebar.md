The calibration module accepts any calibration or uncertainty function in the NEONprocIS.cal package that meets input and output requirements. Here is a list of the current calibration and uncertainty functions, and their appropriate use case(s). To determine which function(s) are appropriate for a given data product, refer to its Algorithm Theoretical Basis Document. For more information about the functions below, refer to their documentation in the NEONprocIS.cal package.

### Calibration functions
**def.cal.conv.poly**: Applies the standard calibration polynomial to a single L0 stream using the CVALA# coefficients in the calibration file, where # indicates the polynomial degree. For example, y = CVALA0 + CVALA1*x + CVALA2*x^2 + ..., where y is the calibrated L0' output and x is the L0 stream.

**def.cal.conv.poly.b**: This function is identical to def.cal.conv.poly, but uses the CVALB# coefficients in the calibration file. 

**def.cal.conv.poly.m**: This function is identical to def.cal.conv.poly, but uses the CVALM# coefficients in the calibration file. 

### Uncertainty functions
**def.ucrt.meas.cnst**: Computes individual L0' measurement uncertainty as a constant value represented by the U_CVALA1 coefficient value in the calibration file. Uncertainty coefficient U_CVALA1 represents the combined measurement uncertainty for an individual reading. It includes the repeatability and reproducibility of the sensor and the lab DAS and ii) uncertainty of the calibration procedures and coefficients including uncertainty in the standard (truth).

**def.ucrt.meas.mult**: Similar to def.ucrt.meas.cnst, but computes individual L0' uncertainty as U_CVALA1*x, where x is the L0 data stream. 

