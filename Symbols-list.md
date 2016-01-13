# Geometric data

| Variable      | Description   | Units  |
| ------------- |:-------------:| -----:|
| Sw | Wing surface | m2 |
| c | Mean aerodynamic Chord|  |
| b | Wing span    |    m |

# Mass and inertial data

| Variable      | Description   | Units  |
| ------------- |:-------------:| -----:|
| m | Mass | kg |
| I_xx_b | Moment of Inertia x-body-axis| kg * m2 |
| I_yy_b | Moment of Inertia y-body-axis| kg * m2 |
| I_zz_b | Moment of Inertia z-body-axis| kg * m2 |
| I_xy_b | Product of Inertia xy-body-plane| kg * m2 |
| I_xz_b | Product of Inertia xz-body-plane| kg * m2 |
| I_yz_b | Product of Inertia yz-body-plane| kg * m2 |

# Controls

| Variable      | Description   | Units  |
| ------------- |:-------------:| -----:|
| alpha | Attack angle | rad |
| beta | Sideslip | rad |
| delta_e | Elevator deflection   | rad|
| ih | Stabilator deflection   | rad|
| delta_ail | Aileron deflection   | rad|
| delta_r | Rudder deflection   | rad|
# Longitudinal Aerodynamic Coefficients

| Variable      | Description   | Units  |
| ------------- |:-------------:| -----:|
| C_L_0 | Lift coefficient evaluated at the initial condition| - |
| C_L_a |Lift stability derivative with respect to the angle of attack| - |
| C_L_de | Lift stability derivative with respect to the elevator deflection| - |
| C_L_dih | Lift stability derivative with respect to the stabilator deflection| - |
| C_L_full | C_L_0 + C_L_a * alpha + C_L_de * delta_e + C_L_dih * ih | - |
| C_D_0 | Drag coefficient evaluated at the initial condition| - |
| C_D_a | Drag stability derivative with respect to the angle of attack| - |
| C_D_full |  C_D_0 + C_D_a * alpha + C_D_de * delta_e + C_D_dih * ih| - |
| C_m_0 | Pitching moment coefficient evaluated at the condition| - |
| C_m_a | Pitching moment stability derivative with respect to the angle of attack| - |
| C_m_de | Pitching moment stability derivative with respect to the elevator deflection| - |
| C_m_dih | Pitching moment stability derivative with respect to the stabilator deflection| - |
| C_m_full | C_m_0 + C_m_a * alpha + C_m_de * delta_e + C_m_dih * ih| - |


# Lateral Aerodynamic Coefficients

| Variable      | Description   | Units  |
| ------------- |:-------------:| -----:|
| C_Y_b | Side force stability derivative with respect to the  
        angle of sideslip| - |
| C_Y_da | Side force stability derivative with respect to the 
         aileron deflection| - |
| C_Y_dr | Side force stability derivative with respect to the 
         rudder deflection| - |
| C_Y_full | C_Y_b * beta + C_Y_da* delta_ail + C_Y_dr * delta_r| - |
| C_l_b | Rolling moment stability derivative with respect to 
        angle of sideslip| - |
| C_l_da | Rolling moment stability derivative with respect to 
        the aileron deflection| - |
| C_l_dr | Rolling moment stability derivative with respect to 
        the rudder deflection| - |
| C_l_full | C_l_b * beta + C_l_da* delta_ail + C_l_dr * delta_r| - |
| C_n_b | Pitching moment coefficient evaluated at the condition| - |
| C_n_da | Pitching moment stability derivative with respect to the angle of attack| - |
| C_n_dr | Pitching moment stability derivative with respect to the elevator deflection| - |
| C_n_full | C_n_b * beta + C_n_da* delta_ail + C_n_dr * delta_r | - |

# Flight condition data

| Variable      | Description   | Units  |
| ------------- |:-------------:| -----:|
| rho | Density | kg/m3 |
| U | Velocity | m/s |
| q | Dynamic pressure   | kg/(m*s)|




