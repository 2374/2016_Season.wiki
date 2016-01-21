If you have been looking through this code for examples, you may have noticed a method in the Shooter class called PIDShooter() or something like that. This is an algorithm specialized for optimizing the motor's acceleration and speed changes by adjusting the voltage in accordance to the current speed, the target (desired) speed, and the error (that is, the difference between the current speed and the target speed). 

While you could just as easily read a wikipedia article on this, I think this is a little more intuitive.

PID stands for proportional-integral-derivative (or Pelvic Inflammatory Disease, depending on who you ask, but certainly not in this context). In a PID controller, three experimentally determined constants (P, I, and D) are maintained for each of these respective components.

Let's look at the code:

``double prevError;
double motorVoltage = 0;
double integral;
double maxRate=9.79;
	
public void PIDShooter(double targetSpeed) {
	double error = targetSpeed*maxRate - getRate();
	double P = 0.005;
	double I = 0.00005;
	double D = -0.005;
	if (Math.abs(error) >= 0) {
		motorVoltage += (error * P) + (error - prevError) * D
				+ (integral * I);
		if (motorVoltage > maxRate) {
			motorVoltage = maxRate;
		} else if (motorVoltage < -maxRate) {
			motorVoltage = -maxRate;
		}
		wheel.set(motorVoltage/maxRate);
		integral += error;
		prevError = error;
	}
}
	
public void resetPid(){
	prevError = 0;
	integral = 0;
	motorVoltage = 0;
}``

^Note that the values up here probably changed throughout lengthy experimentation.

So we have the motor voltage reset such that:
 motorVoltage += (error * P) + (error - prevError) * D + (integral * I);

In other words, you add to the current motor voltage three numbers:

With a constant P (the proportional constant), you add to the voltage P*error. In other words, the difference between the target and the current speeds is multiplied by an experimentally determined constant and added to the current voltage. THIS ADDITION DOES NOT ALWAYS FIX THE PROBLEM. In fact, it rarely does. If it did, I'm sure we'd all be happier, as I wouldn't have to keep writing this, and you wouldn't have to keep reading this. But I press on.

The next number added is integral*I. So I is also an experimentally determined constant, which you can really only assign a value to after you experiment for a while. If you're in calculus, you may know that the integral of a function is the area underneath the curve. In this case, we're trying to find the area between the target speed and the current speed, so what we do is we integrate the error. In other words, we subsequently keep incrementing the integral value by adding the current error to it. The integral value constantly changes, and of course, we add it to the voltage, but not before multiplying it by I.

The final constant applied to the motor voltage is (error-prevError)*D. That is, you find the difference between the previous error and the current error, and multiply it by... you guessed it! Another experimentally determined constant! Isn't that exciting. You can't see it but my face is filled with glee (or utter despondence) as I'm writing this. If you're in calculus by this point, you know that the derivative is defined as the instantaneous rate of change. By subtracting the previous error from the current error, we can get a pretty good idea of the derivative. We multiply this by the constant D to make up for the overshooting or undershooting created by the integral function. Yaaaaay.

Basically, the proportional addition remains pretty standard, and any error caused by that sort of oscillates due to derivative and integral constants getting involved.

So why does this work?

In fact, the theory of PID control originated when it was first implemented in ship steering in 1911, and later analyzed by Nicolas Minorsky in 1922, who noted by observing ship helmsmen that the helmsman would adjust their ship control based not only on the current error with respect to the target speed, but also based on their previous error and the rate of change of their error. By implementing all of these components into a mathematical formula, it became apparent that the proportional term helped the ship adjust against small disturbances. With a more constant disturbance like a gale, the proportional term was not enough, so they added the integral term, and later the derivative term for the sake of control and stability.

Solid. I'm done with this. I hope this makes PID more clear and comprehensible.