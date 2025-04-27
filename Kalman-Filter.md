# **Kalman filter**
## **Functional description**
The kalman filter is a methematical algorithm that provides an efficient and recursive solution to the problem of estimating the state of a dynamic system from a series of noisy and incomplete measurements. It operates by maintening a prediciton correction cycle. It predicts the system's next state based on a mathematical model and then corrects this prediciton using nex measurements as they become available. 

Initially, the filter predicts the state of the system and the associated uncertainty. When a new measurement is received, the filter updates its prediction by calculating a weighted average between the predicted state and the new measurement, the weights being inversely proportional to their uncertainties. This correction reduces the estimation error by optimally combining model information and sensor data.

The Kalman filter assumes that all noiose processes are Gaussion and that the system can be described by linear models. Unde these assumptions, it produces an optimal estimate in the sens that it minimizes the mean squared error.

The process is composed of two main staps repeated at each time iteration : 

1. **Prediction step :** The filter estimates the current state and the associated uncertainty based on the previous state and the system dynamics.
2. **Update step :**  Upon receiving a new measurement, the filter updates the predicted state and uncertainty by incorporating the new information.

Throught this iterative process, the kalman filter continuously refines its estimates, making it particularly suitable for real time applications such as robotics, navigation and control systems where accurate state estimation is critical.

## **Application to our situation**

For our application, we need to calculate the robot's position as accurately as possible so that we can track it. To do this, we use the data captured by the robot itself and by the sonars in the room.

The prediction step estimates the state of system ![Equation](https://latex.codecogs.com/svg.image?\hat{x}^{-}_{k&plus;1}) on the basis of the previous estimate ![Equation](https://latex.codecogs.com/svg.image?\hat{x}_{k}) and its physical model ![Equation](https://latex.codecogs.com/svg.image?F_k). It also produces the covariance matrix of the estimate ![Equation](https://latex.codecogs.com/svg.image?P^{-}_{k&plus;1}) from the covariance of the process ![Equation](https://latex.codecogs.com/svg.image?Q_k) and the covariance matrix of the a posteriori estimate ![Equation](https://latex.codecogs.com/svg.image?P_k).

> ![Equation](https://latex.codecogs.com/svg.image?\hat{x}^{-}_{k&plus;1}=F_k\hat{x}_k)  
> ![Equation](https://latex.codecogs.com/svg.image?P^{-}_{k&plus;1}=F_k&space;P_k&space;F^{T}_{k}&plus;Q_k)  

The update is used to correct the estimated state of ![Equation](https://latex.codecogs.com/svg.image?\hat{x}^{-}_{k&plus;1}) with observation ![Equation](https://latex.codecogs.com/svg.image?z_k) from the senro measurements. There are a linear relation ![Equation](https://latex.codecogs.com/svg.image?H_k),observation model, so the two can be compared. Using covariance ,![Equation](https://latex.codecogs.com/svg.image?P^{-}_{k+1}) ,and observation covariance, ![Equation](https://latex.codecogs.com/svg.image?R_k). We can calculate the gain, the updated state and the state covariance.  
> ![Equation](https://latex.codecogs.com/svg.image?K=P_{k&plus;1}^-H_k^T\left(H_k&space;P_{k&plus;1}^-H_k^T&plus;R_k\right)^{-1})  
> ![Equation](https://latex.codecogs.com/svg.image?\hat{x}_{k&plus;1}=\hat{x}_{k&plus;1}^-&plus;K\left(z_k-H_k\hat{x}_{k&plus;1}^-\right))  
> ![Equation](https://latex.codecogs.com/svg.image?P_k=\left(I-K&space;H_k\right)P_{k&plus;1}^-)  

In the standard Kalman filter, the prediction and update steps alternate to optimally estimate the state of a dynamic system. It is important to highlight that the vectors and matrices can change between iterations, making the Kalman filter particularly well-suited for asynchronous data fusion. Moreover, it is not necessary to perform both steps at every cycle; it is perfectly possible to repeat only prediction or update steps as needed.  

When dealing with nonlinear system models, the Extended Kalman Filter (EKF) is used. It applies a local linearization around the current estimate by using the Jacobians of the state transition function ![Equation](https://latex.codecogs.com/svg.image?f_k) and the observation function ![Equation](https://latex.codecogs.com/svg.image?h_k).  
The EKF prediciton step is defined by :

> ![Equation](https://latex.codecogs.com/svg.image?\hat{x}_{k&plus;1}^-=f_k(\hat{x}_k))  
> ![Equation](https://latex.codecogs.com/svg.image?P_{k&plus;1}^-=J_{f_k}P_k&space;J_{f_k}^T&plus;Q_k)  

The EKF update step is performed as follows : 

> ![Equation](https://latex.codecogs.com/svg.image?K=P_{k&plus;1}^-J_{h_k}^T\left(J_{h_k}P_{k&plus;1}^-J_{h_k}^T&plus;R_k\right)^{-1})  
> ![Equation](https://latex.codecogs.com/svg.image?\hat{x}_{k&plus;1}=\hat{x}_{k&plus;1}^-&plus;K\left(z_k-h_k(\hat{x}_{k&plus;1}^-)\right))    
> ![Equation](https://latex.codecogs.com/svg.image?P_k=\left(I-K&space;J_{h_k}\right)P_{k&plus;1}^-)  

## Setup the matrix

The Kalman matrices will be made up of the sonar and navigation sections. These two parts will be combined in the same matrix to maintain consistency and speed in our calculations. (Je dois continuer mais faut j'avance d'abord dans le code pour que cela soit bien cohérent.)




