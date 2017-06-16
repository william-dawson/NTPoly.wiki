Overview
================================================================================
This module allows you to compute the density matrix using the method of
conjugate gradients.

Method
================================================================================
Here is an example implementation. 


.. sourcecode:: python

      Xk = identity_mat*(nel*0.5/WorkingH.shape[0])
      GradStart = 6.0*numpy.dot((identity_mat - Xk),numpy.dot(Xk,WorkingH))
      mu = numpy.trace(GradStart)/WorkingH.shape[0]
      Gradient = GradStart - mu*identity_mat
      Hk = -1.0 * Gradient
      Gk = -1.0 * Gradient
      for i in range(0,200):
        HHF = numpy.sum(numpy.multiply(Hk,numpy.multiply(Hk,WorkingH)))
        b = numpy.sum(numpy.multiply(Hk,Gradient))
        c = 3.0*numpy.sum(numpy.multiply(identity_mat - 2.0*Xk,HHF))
        d = -2.0*numpy.sum(numpy.multiply(Hk,HHF))
        p = [0, 0, 0]
        p[2] = b 
        p[1] = 2*c 
        p[0] = 3*d 
        roots = numpy.roots(p)
        if 2*c + 6*d*roots[0] > 0:
          step_size = roots[0]
        else:
          step_size = roots[1]
        Xk = Xk + step_size*Hk
        GradStart = 6.0*numpy.dot((identity_mat - Xk),numpy.dot(Xk,WorkingH))
        mu = numpy.trace(GradStart)/WorkingH.shape[0]
        Gradient = GradStart - mu*identity_mat
        Gkplus1 = -1.0 * Gradient
        gamma = numpy.sum(numpy.multiply(Gkplus1-Gk,Gkplus1))
        gamma = gamma/(numpy.sum(numpy.multiply(Gk,Gk)))
        Hk = Gkplus1 + gamma*Hk
        Gk = Gkplus1.copy()


How to Cite
================================================================================
There are two papers to cite here. The first is probably the original paper
using this method:
::
  @article{millam1997linear,
    title={Linear scaling conjugate gradient density matrix search as an alternative to diagonalization for first principles electronic structure calculations},
    author={Millam, John M and Scuseria, Gustavo E},
    journal={The Journal of chemical physics},
    volume={106},
    number={13},
    pages={5569--5577},
    year={1997},
    publisher={AIP}
  }

The second one presented some simplifications that allows for an easier to code
and faster calculation.
::
  @article{challacombe1999simplified,
    title={A simplified density matrix minimization for linear scaling self-consistent field theory},
    author={Challacombe, Matt},
    journal={The Journal of chemical physics},
    volume={110},
    number={5},
    pages={2332--2342},
    year={1999},
    publisher={AIP}
  }