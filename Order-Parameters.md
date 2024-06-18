An order parameter is a concept used  to describe the degree of order across the boundaries in a phase transition system. It quantifies how much a system has transitioned from one phase to another. Order parameters are typically used to characterize phase transitions, such as the transition from a liquid to a solid ( crystallization is one example).

Here are a few key points about order parameters:

Definition: The order parameter is a measure that typically takes a value of zero in one phase (disordered phase) and a non-zero ( usually 1) value in the other phase (ordered phase). 

Types of Order Parameters: The specific nature of the order parameter depends on the type of phase transition:

Liquid-Gas Transition: Density difference between the phases acts as the order parameter.
Continuous and Discontinuous Transitions: In a continuous (second-order) phase transition, the order parameter changes smoothly from zero. In a discontinuous (first-order) phase transition, the order parameter changes abruptly.

The concept of order parameters is crucial in understanding and describing the behavior of materials and systems undergoing phase changes.

In studying crystallization, which is a phase change from a liquid to a solid, Steinhardt bond order parameters are commonly used.
Other cases where order parameters are used are usually found in sampling techniques where the transition happens gradually accross a reaction coordinate, which is typically one order parameter.

Freud python library has implemented some of these order parameters for calculations in simulations. 
One such example for the calculation of q4 and q6 follows : 


     import numpy as np
     import sys, re, os, gsd
     import gsd.hoomd
     import argparse
     import math
     from scipy.spatial import cKDTree as KDTree
     import freud
     from scipy import sparse
     import warnings

     parser = argparse.ArgumentParser(description='Calculate clusters on particles in gsd-file')

     non_opt = parser.add_argument_group('mandatory arguments')

     non_opt.add_argument('-o','--out',\
                     metavar='<gsd-file>', dest='output_file',type=str,\
                     required=False,help='Name for the  out .gsd file with q_6 and q_4 in the v_x,v_y components')

     non_opt.add_argument('-i','--in',\
                     metavar='<gsd-file>', dest='input_file',type=str,\
                     required=True,help='input trajectory *.gsd file')
     non_opt.add_argument('-r','--rmax',\
                     metavar='<cutoff>', dest='rmax',type=float,\
                     required=True,help='input rmax cutoff distance')

     args = parser.parse_args()
     input_file = args.input_file
     output_file = args.output_file
     rmax  = args.rmax
     in_file = gsd.fl.GSDFile(name=input_file,   mode='rb', application='hoomd', schema='hoomd', schema_version=[1,0])
     in_trajectory  = gsd.hoomd.HOOMDTrajectory(in_file)

     t = gsd.hoomd.open(name=output_file, mode='wb')

     for i,frame in enumerate(in_trajectory[:]):

          vel = frame.particles.velocity
          Box = frame.configuration.box[0:3]
          pos = frame.particles.position
          ids = frame.particles.typeid

          L = 4

          ql = freud.order.Steinhardt(L,average=True)
          q4 = ql.compute(system=(Box,pos), neighbors={"r_max": rmax}).particle_order
          ql1 = freud.order.Steinhardt(L,average=False)
          q4_non_av = ql.compute(system=(Box,pos), neighbors={"r_max": rmax}).particle_order

          L = 6
          ql = freud.order.Steinhardt(L,average=True)
          q6 = ql.compute(system=(Box,pos), neighbors={"r_max": rmax}).particle_order

          snapsot_new = gsd.hoomd.Snapshot()
          snapsot_new = frame
          vel_new = np.vstack([q4,q6,q4_non_av]).T
          snapsot_new.particles.velocity = vel_new
          t.append(snapsot_new)

     sys.stdout.write("\nDONE\n")
     sys.stdout.flush()






References : 
https://doi.org/10.1103/PhysRevB.28.784

https://doi.org/10.1063/1.2977970
