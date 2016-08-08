*girdap* consists of set of c++ classes (following c++11 standard) that helps solving problems involving differential operators in space and time. Space is defined by a grid. There is no coded limit to the number of grids a single code can have. Even though not yet implemented, one of the goals of this project is to allow automated interaction between grids, each of which can be governed by a different set of differential equations. 

Most conservation equations have following operators:

\begin{equation*}
\frac{\partial u}{\partial t} + \frac{\partial^2 u}{\partial x^2} = 0 
\end{equation*}