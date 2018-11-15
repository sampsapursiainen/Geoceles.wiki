This example project investigates a synthetic Itokawa-size asteroid with a layered structure. The source files for the surfaces and the orbiter points are located in the folder `example_project`. 

 1. Upload model data to Geoceles:
 
`example_project/measurement_points.dat` 

`example_project/measuremet_orientations.dat` 

`example_project/deep_layer1_points.dat` 

`example_project/deep_layer1_triangles.dat` 

`example_project/surface_layer1_points.dat`

`example_project/surface_layer1_triangles.dat` 

`example_project/detail1_points.dat` 

`example_project/detail1_triangles.dat` 

2. Press button **Visualize surfaces**. 

[[/images/model1.png|]] 

You can opt out the measurement points by unticking "Visible". 

[[/images/surface.png|]] 

To visualize a cutting plane, tick **Cutting plane** and choosing the favorite cutting plane by adjusting the coefficients. For example 0,1,0,0.

[[/images/model_cut.png|]] 

3. Update the Density to 1800 kg/m^3 of each part of the model. Press button **Update density**.

4. Adjust Mesh resolution (m) to 4 m. Press button **Volume mesh**.

5. You can visualize the volume by pressing button **Visualize volume**.

[[/images/model_volume_cut.png|]] 

6. Adjust **Lead field size** to 5000. Tick box **LF basis interp.**

7. Compute the forward model for the background by pressing the button **Lead field**.

8. To compute the forward model for the model structure, go to Menu --> Forward tools --> Generate synthetic gravity data. To create the layered density model with the detail anomaly in the deep interior, adjust the densities of the Deep layer 1 to 2000 kg/m^3, keep Surface layer 1 at 1800 kg/m^3 and the Detail 1 to 300 kg/m^3 if simulating a void-like very porous interior anomaly or to 2800 kg/m^3 if simulating a high-density boulder in the deep interior. Press **Update density**. In the Generate synthetic gravity data window, adjust radii to 0. In case you want to generate a spherical perturbation inside the asteroid, you can specify its location and size in the tool and also specify the perturbation. The button Plot sphere(s) plots the mass perturbation sphere specified with the tool. Press **Compute data**.

9. To invert the forward model computation results, got to Menu --> Inverse tools --> IAS MAP estimation. Choose the parameters. For example with the example project, choose Data normalization to Maximum entry, Scaling parameter to 10^32 if simulating low-density anomaly and 10^26 if high density anomaly. Choose the number of IAS MAP iterations from the low range, for example 1 or 2. Press **Start**.

10. From the Visualization type, choose **Recon. (volume)**. Press button **Visualize volume**. 

[[/images/reconstructions.png|]] 

# Quick flow diagrams for analysis:

[[/images/Dia1.png|]] 

[[/images/Dia2.png|]]

[[/images/Dia3.png|]]

