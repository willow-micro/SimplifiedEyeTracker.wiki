# What is Fixations?
See: [Learn about the different types of eye movement - Tobii Pro](https://www.tobiipro.com/learn-and-support/learn/eye-tracking-essentials/types-of-eye-movements/)

_Fixations are the most common feature of looking that eye tracking researchers analyze to make inferences about cognitive processes or states that they are interested in probing. Fixations are those times when our eyes essentially stop scanning about the scene, holding the central foveal vision in place so that the visual system can take in detailed information about what is being looked at._

# Fixation Detection
There are multiple ways to detect fixations. 
SimplifiedEyeTracker have an algorithm which uses thresholds for angular velocities and its durations.

To detect fixations in real-time, we need to check gaze data when it's available. In Tobii.Research.x64, we can watch it with the GazeDataReceived EventHandler. For example, the Tobii EyeTracker 4C fires the event with 90Hz (about every 11ms).

## Angular Velocities
We need a threshold of angular velocities for fixation detection. In SimplifiedEyeTracker, angular velocities are described in deg/s. 

By default, SimplifiedEyeTracker uses a current gaze vector, a previous gaze vector and a sampling interval to calculate it.
The velocity threshold is 30deg/s by default. You can change it in the constructor of EyeTracker.

## Durations
We also need a threshold of velocity durations for fixation detection. In SimplifiedEyeTracker, velocity durations are described in ms. 

This value describes "How long the eye keeps gaze without saccades?". By default, SimplifiedEyeTracker detect fixations when angular velocities are lower than velocity threshold for 150ms or more.