---
layout: page
title: Challenge Details
permalink: /challenge-details/
---

<nav class="toc" aria-label="On this page">
  <strong>On this page</strong>
  <ul>
    <li><a href="#general-rules">General Rules</a></li>
    <li><a href="#challenge-structure">Challenge Structure</a>
      <ul>
        <li><a href="#qualifying">I. Qualifying</a></li>
        <li><a href="#simulated-tournament">II. Simulated Tournament</a></li>
        <li><a href="#real-world-finals">III. Real-world Finals</a></li>
      </ul>
    </li>
    <li><a href="#deployability">Deployability</a></li>
    <li><a href="#simulator">Simulator</a></li>
    <li><a href="#dataset">Real-world Dataset</a></li>
  </ul>
</nav>

## General Rules
{: #general-rules}

- Participants may participate alone or in teams.
- Individuals are not allowed to participate in multiple teams.
- Each team needs to have a contact person and provide an email address through which they can be reached.
- Cash prizes will be paid out to an account specified by the contact person of each team. It is the responsibility of the team's contact person to distribute the prize money according to their team-internal agreements.
- To be eligible to win prizes, participants agree to release their code and models as well as publish a report about their methods so that the research community can reproduce and benefit from the results.
- The organizers reserve the right to change the rules if doing so is necessary to resolve unforeseen problems.
- The organizers reserve the right to disqualify participants who violate the rules or engage in scientific misconduct.

## Challenge Structure
{: #challenge-structure}

The challenge is divided into three stages, I. Qualifying, II. Simulated Tournament, and III. Real-world Finals. You can develop your agent locally and upload your solution to the cloud server (supported by Huawei Cloud) for evaluation. In the evaluator, environments are modified in different ways to simulate various real-world problems. The modification is not directly accessible to the participant.

### I. Qualifying
{: #qualifying}

- An ideal environment (no disturbance is added) with a general-purpose robot (KUKA iiwa14 LBR) will be released to the public.
- This stage aims to familiarize with the task, the environments, and the API.
- Every interested person/team can download the docker image of the challenge and develop their algorithms. You could also clone the environment directly from GitHub, but we only accept submissions of the docker image.
- Each team will develop a single agent that is able to play the whole game. An agent needs to be submitted by the end of this stage.
- A baseline agent will be provided to test and validate your agents.
- Based on the evaluation, the agents will be categorized into three levels: Deployable, Improvable, and Nondeployable. Only Deployable and Improvable agents are qualified for the tournament stage. Further details about the deployability can be found in [**Deployability**](#deployability) below.
- The evaluator in the cloud server is modified to simulate different types of real-world problems. These modifications include but are not limited to *disturbances*, *observation noise*, *loss of tracking, model mismatch,* and *imperfect tracking controller*.
- No report is required.
- Additional environments are provided to train skills relevant to air hockey ([hit, defend, prepare](https://air-hockey-challenge-2027.readthedocs.io/en/latest/qualifying.html)).
- **Registrations to the challenge will be accepted for all the duration of the qualifying stage.**

### II. Simulated Tournament
{: #simulated-tournament}

- Submitted agents will play against each other in a double round-robin schedule. The games will be played over the course of 1 month, so teams will be able to adjust and improve their agents during this stage.
- The evaluator in the cloud server is modified to simulate different types of real-world problems. These modifications include but are not limited to *disturbances*, *observation noise*, *loss of tracking, model mismatch,* and *imperfect tracking controller*.
- The game is played based on the [Game Rules]({{ '/game-rules/' | relative_url }}).
- The match follows the regular [air hockey rules](https://goldstandardairhockey.com/usaa-official-rules-of-air-hockey/) with slight modifications.
- Each match lasts 15 minutes (45,000 steps).
- The agent will lose the game if it is classified as non-deployable during the match.
- Each agent has 15 seconds (750 steps) to execute a shot that crosses the centerline. The 15 seconds begin when the puck enters and remains on that player’s side of the centerline. A violation of this rule is a foul.
- If the agent accumulates three fouls, it will lose one point.
- A match win will accumulate 3 points, a draw will get 1 point, and a loss will get 0 points.
- The ranking of the Simulated Tournament will be determined by the total score at the end of the stage.

{% include video.html name="simulation" alt="Simulated air hockey game between two robot arms" width=600 height=450 %}

### III. Real-world Finals
{: #real-world-finals}

- The top 4 teams from the Simulated Tournament will be eligible to play in the Real-world Finals on the real robot setup.
- Teams will play in an elimination bracket consisting of two semi-finals, a third-place match, and a final.
- The ranking of the Real-world Finals will be determined by the outcome of these matches. The prize money will be determined according to this ranking.
- The game rules will be identical to the Simulated Tournament.

{% include video.html name="realworld" alt="Robot arms playing air hockey on the real table" width=302 height=400 class="narrow" %}

## Deployability
{: #deployability}

Each deployability metric is assigned one or multiple penalty points based on the level of risk. The deployability score is counted when the constraints of the evaluation metric are violated.

- **Violations of the End-Effector's Position Constraints [3]:** The desired x-y-position of the end-effector should remain within the boundaries of the table. The z-position of the end-effector should remain within a range.
- **Violations of the Elbow and Wrist Link Height Constraints [3]:** The elbow and wrist link should remain high enough.
- **Violations of the Joint Position Limit Constraints [2]:** The desired position command should not exceed the position limits.
- **Violations of the Joint Velocity Limit Constraints [1]:** The desired velocity command should not exceed the velocity limits.
- **Computation Time [0.5-2]:** The computation time at each step should be shorter than 0.02s.

## Simulator
{: #simulator}

The simulator specification of the Robot Air Hockey Challenge is summarized in the following:

- **Simulator:** [MJLab](https://github.com/mujocolab/mjlab), built on [MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp)
- **Simulation frequency:** 1000 Hz
- **Control Frequency:** 50 Hz
- **Observation:**
  - Robot:
    - Joint Positions [radians]
    - Joint Velocities [radians/s]: Computed by finite difference
  - Camera (simulated RGB-D camera, Stereolabs ZED X):
    - RGB image
    - Depth image
    - The puck state is not provided directly. A baseline agent with a puck tracker will be provided, which teams may use if they wish.
- **Control Action:**
  - We try to set the simulation as close as possible to the real-world setup. The robot is controlled by torque at 1000 Hz. We use a feed-forward + PD controller to determine the joint torque that tracks the desired joint position and velocity.
  - A 20-step interpolation is required in the agent's adjacent control commands (the agent control frequency is 50 Hz). We provide different types of polynomial interpolation upon requirements.

## Real-world Dataset
{: #dataset}

We will provide a dataset of two experts playing on the real robot setup. This dataset should help with closing the sim-to-real gap for perception.

The dataset includes:

- **RGB-D:** images from the RGB-D cameras (Stereolabs ZED X)
- **Puck state**
- **Robot state**
- **Constraint violations**
- **Goal events:** when a goal is scored
