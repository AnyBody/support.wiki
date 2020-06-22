
Please note that there are two steps in this modeling task, kinematics and kinetics:

### Kinematics:
First you will have to connect the EXO and the human kinematically. Here you need to make up your mind if you want this connection to be kinematically determined or not.

Determined kinematic: If you go for a kinematic determined solution you will need to add exactly the same amount of constraints between the EXO and the human as you have dof in the EXO. So as example an EXO with two parts connected by a revolute joint would need exactly 7 constraints to the human for it to work.

Overdetermined kinematic: If you want the to capture sliding between the EXO and the human better you may want to use an over determined approach so add more constraints between EXO and human but have these as soft then the solver will make a compromise between them.

Make sure to have no reactions to be on when you create these drivers (Reaction.Type= {Off})

#### Determined kinematics
The following approach can be used to attach an exo to the human, it is important to keep a running model and not to attempt the full solution from the start. So the idea is to start which something that runs, then gradually work towards the human EXO connection wanted, always keeping a model that runs kinematically. The steps below will create a model which makes the EXO follow the human motion in sync, note that this is just the motion and you can control the applied EXO torques as desired.

1. Make sure the human model run kinematically
2. Bring the EXO into the model
3. Adjust r0 and Axes0 of EXO model to match human position (Note this do not need to be a 100% exact since r0 and Axes0 only serves as the initial guess for the kinematics nothing else)
4. Add drivers to ALL DOF in EXO (use e.g. these objects AnyKinLinear, AnyKinRotational AnyKinEqSimpleDriver) 
5. Ensure the model run kinematically, this model will not have any human EXO connection
6. Create measures and drivers between pelvis and equivalent EXO segment (use e.g. these objects AnyKinLinear, AnyKinRotational AnyKinEqSimpleDriver), remove equivalent drivers from previous step, check that model runs. So if you add 6 constraints between EXO and human remove the equivalent 6 drivers added in step 4.
7. Remove hip drivers from EXO model replace them by connection to the human, ensure the model is running.
8. Continue this approach until EXO is driven by human motion, for each change ensure the model is running
9. Remove all reactions from the drivers/constraints added by setting Reaction.Type={Off} forces can be transmitted by contact elements, default is that they are "On"

#### Overdetermined Kinematics
It is possible to use overdetermined kinematics to define the connection between the human and the EXO. This can allow a motion between the EXO and the human to occur see [Kinematic tutorial ](https://anyscript.org/tutorials/Making_things_move/index.html). 

The process of doing this is the same as for determined kinematics, but there are these differences:
1. The constraints in the drivers needs to be made not "Hard" but "Soft"   e.g. `CType = {Soft, Soft, Soft}`
2. The solver in the study needs to be changed to use the overdetermined solver.
 `  InitialConditions.SolverType = KinSolOverDeterminate;
    Kinematics.SolverType = KinSolOverDeterminate;`
3. More constraints can be added to make it overdetermined, and the solver will then distribute the error between the drivers. 

### Kinetics:
Here you need to ensure forces are transmitted correctly

First you will need to supply  a torque to the EXO. This can be supplied using e.g. AnyForce object applied on the EXO joint, you can create interpolation functions to represent any torque angle relation (AnyFunInterPol), this is a passive model.

Alternatively to adding an elastic passive force like above you can also apply an optimal force/torque, this can be done by the use of an AnyReacForce object on the DOF in the EXO you would like to carry the loads. This will essentially create an optimal force with no cost in the muscle recruitment, you can see this an as optimal controlled engine. It will not change motion but carry all loads on the specific DOF. By examining the output from this object  (Force/moment) and the motion in the DOF it was added on, you can get an idea on how if a passive spring can be created to do the same.

After having supplied the torque to the EXO contact between the EXO and the human need to be created.

Note than in AnyBody you can choose to separate reactions from your kinematic constraints, here we use the conditional contact elements to create the interface forces, and it is possible to have more contact forces than you have kinematic constraints, the reactions in the drivers has been disabled in previous step.

The best approach is to create conditional contact muscles between the human and the exo, the best place to look for how this is done is in the SeatedHuman model in the file "Support.any" file. There is also a wiki entry on the subject please see
[Wiki on contact muscles](https://github.com/AnyBody/support/wiki/All-about-FrictionContactMuscles)

### Alternative approach
Instead of having rigid kinematic connections between the EXO and the human, you can also use force dependent motion (FDK)  [Tutorial on Force Dependent Motion](https://anyscript.org/tutorials/ForceDependentKinematics/index.html) to calculate the motion between EXO and human and the loads being transferred. This is a more advanced approach and it also a computationally more expensive than the approach outlined above, so it should only be used if the small motion between EXO and human is of particular interest and by experienced users since FDK adds significantly model complexity. It requires the combined stiffness of EXO/Human in contact areas to be estimated and applied in the model. Using this approach for all DOF between EXO and human removes the need for conditional contact muscles, the contact forces will eventually all be replaced by spring forces. 

The steps 1-8 are the same as above but with additional steps towards the end so start with a kinematically determined model and make this run before trying to add FDK. 

1. Make sure the human model run kinematically
2. Bring the EXO into the model
3. Adjust r0 and Axes0 of EXO model to match human position (Note this do not need to be a 100% exact since r0 and Axes0 only serves as the initial guess for the kinematics nothing else)
4. Add drivers to ALL DOF in EXO (use e.g. these objects AnyKinLinear, AnyKinRotational AnyKinEqSimpleDriver) 
5. Ensure the model run kinematically, this model will not have any human EXO connection
6. Create measures and drivers between pelvis and equivalent EXO segment (use e.g. these objects AnyKinLinear, AnyKinRotational AnyKinEqSimpleDriver), remove equivalent drivers from previous step, check that model runs. So if you add 6 constraints between EXO and human remove the equivalent 6 drivers added in step 4.
7. Remove hip drivers from EXO model replace them by connection to the human, ensure the model is running.
8. Continue this approach until EXO is driven by human motion, for each change ensure the model is running
9. Determine how many of the 7 DOF you would like to have determined by FDK, it does not need to be all of them.
10. For the selected DOF change the Constraint.Type in the drivers from step 6 and 8 from "Hard" to "ForceDep"
11. Create kinematic measures between EXO and Human in the EXO/human contact areas (AnyKinLinear) and supply  AnyForce objects representing combined stiffness of EXO and human soft tissue in this region, this will essentially be springs in the model. 
12. In the AnyBodyStudy remember to  set the ForceDepKinOnOff  to "On", in the InverseDynamic folder, default is "Off".
13. Introduce the ForceDep gradually,this will make it easier to understand and debug. 

