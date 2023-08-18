+ [If the model fails with a Newton relaxation too small. (final force error = XXX) please consider these points](#if-the-model-fails-with-a-newton-relaxation-too-small-final-force-error--xxx-please-consider-these-points)
+ [What is a reasonable Value for the ForceTol?](#what-is-a-reasonable-value-for-the-forcetol?)
+ [MaxNewtonStep](#maxnewtonstep)
+ [Choosing the FDK DOF](#choosing-the-fdk-dof)
+ [If the model fails with a kinematic error](#if-the-model-fails-with-a-kinematic-error)
+ [AnyForceSurfaceContact](#anyforcesurfacecontact)
+ [Introduce FDK stepwise](#introduce-fdk-stepwise)
+ [My solution converges very slowly why?](#my-solution-converges-very-slowly-why?)
+ [How to monitor the FDK convergence](#how-to-monitor-the-fdk-convergence)
+ [Does the initial guess on the position of the FDK DOF make a difference](#does-the-initial-guess-on-the-position-of-the-fdk-dof-make-a-difference)
+ [More Info](#more-info)

## If the model fails with a Newton relaxation too small. (final force error = XXX) please consider these points

+ This error means that the solver failed to make the force residual lower than the ForceTol defined in the AnyBodyStudy.
+ When you run the FDK it will start by inserting the driver positions for the DOF you have made force dependent. The first thing which happens is that the kinematics is solved. Then it will then start to alter the FDK DOF to get rid of the residuals, if that fails you will get a force error like the one above.
+ If you only have forces ie. linear translations to be force dependent then the number of the force error is in Newtons if you have it mixed with rotational dof the number can also be in Nm.
+ If you increase the ForceTol it simply means that there will be a higher residual forces in the constraints you are trying to make zero or reduce to be below the limit you give in the ForceTol.
+ The remaining residual in the FDK dof can be seen in the driver function of the FDK DOF. Keep in mind that this error can be seen as an artificial reaction in the model which has no cost for the human model, so it is recommended to have it low.
+ There is a practical limit to how low the ForceTol can be, essentially the stiffer structures appearing around the FDK DOF the higher this tolerance needs to be because the kinematic tolerance cannot be infinitely small. The ForceTol cannot be smaller than the force difference arising from moving the FDK DOF with the magnitude of the kinematic tolerance.
+ If the model fails at the first time step consider to alter the initial position of the DOF you have as FDK, so that the initial position is closer to where you expect the solution to end. Example: you have a revolute knee joint which should be FDK on one or several of the linear DOF. In the revolute joint you cannot alter the driver positions these will be zero always. So instead replace the joint with an AnyKinLinear and AnyKinRotational driven by an AnyKinEqSimpleDriver, in this way you can alter the DriverPos value to non-zero values that can be closer to the solution. If the model contains surface contact it can be a good idea to ensure a small amount of initial contact.


## What is a reasonable Value for the ForceTol? 

It depends on the model. The ForceTol defines the maximal residual force in the FDK degree of freedom. So if the difference in the force in the range of the force tolerance results in a very small change in the kinematics, this value might be ok. For contact simulations, we are often quite happy using a tolerance of around 1N or even larger (10N).


## MaxNewtonStep

This setting decided how far the FDK solver may go in one step. If the model has a linear DOF a values of 1 means it can go 1 meter, this can create problems for the surface contact which may fall into a wrong solution for such big steps. So try to limit this value to something you think the surface contact can handle without that it penetrates too deep, so for example 0.001, if the value becomes to small it may slow down the analysis, so this is a tradeoff between speed and stability.

## Choosing the FDK DOF

It can have a major impact on your model, which DOF you choose to be controlled by FDK. Basically if you want to drive for example five DOF in a knee, it is a good idea to try to choose these measures in a way that they will change as little as possible when the model is running. This will make it easier for the solver to find the solution. In the same line of thought it can be important to add a gearing on the linear or rotational FDK DOF, which can make them more "equal". This can be done by feeding the measure (either the linear or rotational) through a AnyKinMeasureLinComb with a constant in and then apply the FDK on this measure instead of the original measure.

Note that when the solver is running it may change the FDK DOF as much as the MaxNewtonStep allows, and the MaxNewtonStep do not make a difference if the measure is linear or rotational, this is why it can be important to make a gearing so that influence of a change in a linear DOF is comparable with a similar change of a rotational DOF, doing this can significantly improve the convergence of the model.

See example below. 
The gearing needs to be larger or smaller than one, depending on the problem.

```
//Modify this to be your own rotational measure
AnyKinRotational rot ={  
     Type=RotAxesAngles;
     AnyRefFrame &ref1=.Global;
     AnyRefFrame  &ref2=.dummy;
};
//These lines makes a gearing on the rotational measure above
//modify the Gearing to fit your problem and be aware that ForceTol is now indirectly changed for this measure     
AnyKinMeasureLinComb RotGearing ={
      AnyKinRotational &ref=.rot ;
      AnyVar Gearing=2;
      Coef ={{Gearing,0,0},{0,Gearing,0},{0,0,Gearing}};
      OutDim =3;
};
```


Please note that the gearing effectively alters the ForceTol

## If the model fails with a kinematic error

+ Ensure that the model handles reasonable driver values of your FDK DOF. When solving for the solution the solver will alter these driver values seeking to remove the reactions, so it will try out many combinations of driver values. This means that it is important that the kinematic model is robust to such alterations.
+ Use the Force recreate view or press CTRL + F12 while the model is running. This forces the ModelView to update and it may provide some insight into which solution the solver is trying to find. 

## AnyForceSurfaceContact

If the surface has thin parts is a good idea to remove the backside of the surface so that it becomes open. This ensures that the forces will continue to grow as the surfaces are compressed into each other. If the surface is thin it will at a certain point be "pushed" out on the backside, using open surfaces prevent this and ensures that the FDK solver can find the correct solution. If the surfaces has no backside it becomes important that they do not initially have a lot of contact (depends on boundingbox size), the solver has a "history" built in. Imagine two open surfaces pushed all the way through as the first frame of the analysis, this would predict zero contact. If on the other hand the same surface had started outside  with no contact and gradually pushed through it would have been ok. So for open surfaces try to start the model with little or no contact.  

If you are using AnyForceSurfaceContact contact make sure that the contact force works as intended. This can be done simply by creating a standalone model consisting of

+ A fixed reference frame with one of the surfaces attached
+ A segment with the second surface defined
+ A prismatic joint between the segment and fixed reference frame
+ A driver enforcing the prismatic joint to make the two surfaces start by having no contact continuing until there is a deep penetration.
+ Then in the AnyForceSurfaceContact read out the result force and ensure that the force is not declining too rapidly after having reached peak force. This is important because the FDK solver may try out penetrations which are deep and it may cause the solution to get stuck on the “wrong” side of the surface. A simple solution can be to add extra surfaces below the real surface and create contact between these. They will act as a safety net, but should never be in contact when the solution has been found. After running a kinematic analysis also inspect the forces arising in the AnyForceSurfaceContact object for smoothness, if the curves appears jagged, the FDK solver will converge slowly or get stucked. In the same model also add a AnyDrawForceSurface to see the contact forces, this may reveal the problematic areas of the surface.


## AnyForceSurfaceContact: Does it matter which is the master and which the slave surface? And when should I use a Single Sided calculation?

If you don’t use single sided contact, it should not make a difference which surface is master and which is slave. If the single sided calculation is switched on, only the surface of the slave is used to calculate the distance of the vertices of the master surface. So if one surface is smoother (in terms of surface normals) this should be chosen as the slave surface.

## AnyForceSurfaceContact: What is a good value for the Pressure Module in the definition of ForceSurfaceContact between a PE insert and a Cobalt-Chrome Implant?

The PressureModule in the contact model is a value in N/m^3 The contact model is implemented very close to the model mentioned in the paper of Bei and Fregly: Multibody dynamic simulation of knee contact mechanics. Here, a pressure is calculated using material properties as a function of a maximal penetration h. You can use the same theory for the calculation of the Pressure Module. As far as I remember the Abaqus contact model, this is closely related to the pressure overclosure. We often use values in the range around 1e11, reducing this if the solver fails to solve and checking the penetration. There is also a discussion on the forum about this topic. In particular for the knee, 4e9 has been used.


## Introduce FDK stepwise

+ When introducing FDK DOF's to the model, do it stepwise, one DOF at the time, and for each step ensure it runs as expected and that the solution is stable before introducing additional DOF with FDK.


## My solution converges very slowly why?

The convergence of the Newton algorithm depends a lot on the initial guess and the smoothness of the problem. Typically non-smoothness can arise from the surface contact.


## How to monitor the FDK convergence

The residual force/moment on the DOF's with FDK can be seen in the Constraints.Reaction.RefFrameOutput of the DOF in the ModelTree. Find the DOF which has FDK applied in the ModelTree and locate the Constraints.Reaction.RefFrameOutput. Initially when the analysis is starting the values will be high and you will then see these values decreasing gradually, the FDK step has converged when all FDK DOF reactions are less than the InverseDynamics.ForceTol defined in the study. Monitoring these values might help you understand what goes on and why the FDK may not converge, it can also be used to discover how close the initial position of the FDK DOF (defined by it's driver) is to the equilibrium position.

## Does the initial guess on the position of the FDK DOF make a difference

Yes the position makes a difference for the first frame. For the initial guess of the driver value of a FDK DOF, it is important that the initial guess of the driver is chosen carefully so that the surface penetration is not too big initially. 

## More info

+ Read more about the FDK solver [here](http://www.anybodytech.com/fileadmin/AnyBody/Docs/Tutorials/chapX_ForceDependentKinematics/lesson3.html).