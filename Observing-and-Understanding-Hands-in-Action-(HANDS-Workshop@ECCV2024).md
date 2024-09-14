## Challenge Overview

This challenge focuses on the synthesis of physically plausible hand-object interactions that leverage object functionalities.
The goal of the challenge is to utilize demonstration trajectories from existing datasets to generate hand-object interaction trajectories that are sufficient for completing the specified functions in a designated physical simulation environment. 
The participants need to synthesize trajectories that can be rolled out in the simulation environment. These trajectories need to utilize the object's functions to achieve the task goals from the given initial state of the task.

We use the OakInk2 dataset as the source of demonstration trajectories in this challenge. OakInk2 contains hand-object interaction demonstrations centered around fulfilling object affordances. In this challenge, we transfer these manipulation demonstrations to a different embodiment for the simulation environment to obtain the raw demonstration trajectories.

This challenge provides the following resources:
+ A toolkit for setting up the simulation environment;
+ Relevant object assets and task initial conditions;
+ Raw demo trajectories transferred from corresponding primitive task in OakInk2.

Participants need to submit the following files (two methods):
+ (Method 1) Code snippets and corresponding instructions for rolling out trajectories in the simulation environment. (Only inference, no need for training)
+ (Method 1) Model weight files if the submitted code requires them to run.
+ (Method 2) Full simulator states of all synthesized trajectories.

The submission can be in three forms: 
1. upload a link pointing to a public code repository containing the executable code and weights; 
2. upload an archive containing the executable code and weights;
3. upload an archive containing the full simulator states of all synthesized trajectories.

## Important Dates
+ Submission deadline for results: September 15, 2024 (11:59PM PST)
+ Results will be shared during the HANDS workshop at ECCV 2024 on September 30, 2024

## Rules
+ The evaluation will only happen on tasks that only involve the right hand.  Participants can still use all the demonstration trajectories released, including tasks for left hands and both hands.
+ Participants can tweak the simulation parameters as long as they explicitly state which aspects of the environment have been modified. Note that a change in simulation parameters may invalidate the evaluation environment, potentially leading to rollout failure.

## Get Started 

Please use the provided toolkit (this repo) to bootstrap development. Asset download links can also be found in the README.

## Support

Please report issues in our Github repository. 

## Evaluation

+ In the evaluation of the challenge, a certain number of particles are initialized in the source container, and the success of the model is determined by calculating the proportion of particles transferred to the target container. The evaluation metric is the average success rate in the test scenes.
+ Participants can change the pose of the target container and the starting pose of the hand, as long as these changes are explicitly stated. The pose of the source container should NOT be changed.

## Submission Method

Results can be submitted in two ways: 
+ Public submission, submit the link in an issue of this repository (GitHub/Hugging Face/Google Drive).
+ Email submission, send an email to kelvin34501 AT sjtu.edu.cn and provide instructions to download the submission files.