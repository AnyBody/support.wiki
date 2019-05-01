# Suface Contact Modeling

## What is a good value for the Pressure Module in the definition of ForceSurfaceContact between a PE insert and a Cobalt-Chrome Implant?

The PressureModule in the contact model is a value in N/m^3The contact model is implemented very close to the model mentioned in the paper of Bei and Fregly: Multibody dynamic simulation of knee contact mechanics. Here, a pressure is calculated using material properties as a function of a maximal penetration h. You can use the same theory for the calculation of the Pressure Module. As far as I remember the Abaqus contact model, this is closely related to the pressure overclosure. We often use values in the range around 1e11, reducing this if the solver fails to solve and checking the penetration. There is also a discussion on the forum about this topic. In particular for the knee, we 4e9 has been used.

## What is a reasonable Value for the InverseDynamics.ForceDepKin.MaxNewtonStep and ForceTol? 

The InverseDynamics.ForceDepKin.MaxNewtonStep should be related to dimensions of the model, it can be tempting to increase the value from the default one, since it may speed up the solution, but the drawback can be that the solver may not find a solution, so if you want to increase it be careful and watch out for lost numeric stability and contact detection in unintended locations see section on thin surfaces below.
For the ForceTol: it depends on the model. The ForceTol defines the maximal residual force in the degree FDK degree of freedom. So if the difference in the force in the range of the force tolerance results in a very small change in the kinematics, this value might be ok. For contact simulations, we are often quite happy using a tolerance of around 1N or even larger (10N).

## My solution converges very slowly why?
The convergence of the Newton algorithm depends a lot on the initial guess and the smoothness of the problem. Typically non-smoothness can arise from the surface contact.

## Does the initial guess on the position of the FDK DOF make a difference
Yes the position makes a difference for the first frame. For the initial guess of the driver value of a FDK DOF, it is important that the initial guess of the driver is chosen carefully so that the surface penetration is not too big initially. 

## Does it matter which is the master and which the slave surface? And when should I use a Single Sided calculation?

If you don’t use single sided contact, it should not make a difference which surface is master and which is slave. If the single sided calculation is switched on, only the surface of the slave is used to calculate the distance of the vertices of the master surface. So if one surface is smoother (in terms of surface normals) this should be chosen as slave surface.


## My surface is thin, does it matter if the backside is present?

Yes it may matter, so it is best to avoid having the backside present in a thin shaped surface. The explanation is that when the FDK solver search for the solution it may push the surfaces together so much that contact will appear on the backside of the surface, which is not intended. This means the contact detection can get "stuck" in the wrong solution, this is avoided by removing the backside. Visually this can be checked by looking at the contact forces using the AnyDrawForceSurface object. The problem may to some extend also be reduced by using a lower MaxNewtonStep value, since it may prevent the solver from trying to do a unreasonable deep penetration, that would make contact on the back side, but this is however not a 100% secure method.


## Is there a simple way to test my surfaces for smoothness before running a FDK solution. 

Yes simply make a simple model having one surface placed on a AnyFixedRefFrame and the second surface on an AnySeg. Then create a AnyPrismaticJoint on the segment and drive the surfaces into contact. After running a kinematic analysis inspect the forces arising in the AnyForceSurfaceContact object for smoothness, if the curves appears jagged, the FDK solver will converge slowly or get stucked. In the same model also add a AnyDrawForceSurface so see the contact forces, this may reveal the problematic areas of the surface.
