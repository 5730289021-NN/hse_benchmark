# Humanoid State Estimator: Testing Candidates

This is a research shortlist for comparing [HSE](https://github.com/5730289021-NN/hse), a standalone C++ humanoid floating-base estimator. HSE fuses joint encoder positions (and optionally velocities), IMU measurements, and foot normal forces; it estimates the floating-base state and joint state, with optional planned-foot anchoring.

No candidate was built or benchmarked for this scan. This README records implementation overlap and practical test requirements, not comparative accuracy claims.

## Closest implementations

| Candidate | What overlaps with HSE | Testing suitability and limitations |
|---|---|---|
| [MCValinor / WAIKO](https://github.com/jrl-umi3218/mc_state_observation) (JRL) | Humanoid IMU, encoder-derived contact kinematics, force-informed contact handling, and floating-base/leg odometry. Valinor separates tilt estimation from contact odometry; WAIKO integrates contact corrections into its complementary filter. | **Strong humanoid baselines.** The repo has observer test configurations and a CMake test runner (`tests/Test_MCValinor.yaml`). Requires `mc_rtc` and robot-specific observer configuration; a shared-log adapter is needed for fair offline replay. These observers estimate the base, not HSE's filtered joint state. |
| [MCKineticsObserver](https://github.com/jrl-umi3218/mc_state_observation) (JRL) | Tightly couples IMU data, encoder-derived centroid/contact kinematics, and contact force/torque measurements to estimate proprioceptive odometry, contact state, and gyro bias. | **Best rich-sensor humanoid comparator.** There is a dedicated test configuration (`tests/Test_MCKineticsObserver.yaml`), but it has the same `mc_rtc` integration cost. Its viscoelastic contact and wrench model uses more detailed force/torque inputs than HSE's current foot-normal-force support selection. |
| [Legged Robot State Estimation](https://github.com/ShahramKhorshidi/legged_robot_state_estimation) | Offers four base estimators (EKF, SO(3) UKF, contact-aided InEKF, and decoupled orientation/KF) using IMU, encoder kinematics, and contact information. | **Best algorithm sweep.** Python demos, numerical tests, robot descriptions, and example sensor trajectories are present. Examples use Solo12/Go1 quadrupeds, so robot morphology and contact geometry differ; these estimators do not return HSE's filtered joint positions/velocities. |
| [HumanoidStateEstimator](https://github.com/CZtheHusky/HumanoidStateEstimator) | Humanoid-specific Python estimator using joint measurements, IMU, contact wrenches/probabilities, and Pinocchio; combines a generalized-momentum observer with a Kalman filter. | **Useful log-replay candidate.** `validate_estimator.py` accepts recorded logs and reports position/velocity errors. You must provide the URDF and compatible log; no robot model or log is bundled. Its public output structure exposes base position/velocity and contact-related estimates, but not base orientation, so compare only common outputs unless that interface changes. |
| [legged_robot_state_estimator](https://github.com/wei-hsuan-cheng/legged_robot_state_estimator) | C++ floating-base contact-aided InEKF and linear-KF options; runtime URDF, IMU, joint, and contact interfaces; includes an H2-based runtime configuration. | **Promising C++ alternative, with ROS 2 coupling.** Focused automated tests cover stationary contacts, contact changes, and filter interfaces. The test fixture is a two-wheel robot rather than a humanoid, and ROS 2 Jazzy plus scheduled-contact inputs are required. |

## Related implementations, not independent baselines

| Repository | How to use it |
|---|---|
| [hse_warp](https://github.com/5730289021-NN/hse_warp) | Companion Python/Warp implementation of HSE, with the same estimator inputs and outputs. Use it for C++/Python parity checks, not as an independent algorithm baseline. Its README documents CPU smoke tests; CUDA execution is not covered by those tests. |
| [state-observation](https://github.com/jrl-umi3218/state-observation) | Provides reusable humanoid tilt estimation and `LeggedOdometryManager` contact/kinematics tools. These are estimator components, not by themselves a complete HSE-like sensor-to-base estimator. |
| [hrpsys-state-observation](https://github.com/isri-aist/hrpsys-state-observation) (ISRI) | Historical OpenRTM implementation. `TiltEstimator` and `KineticsObserver` consume IMU/joint/contact-related signals, but the inspected KineticsObserver publishes RPY rather than a floating-base pose/velocity estimate. Treat it as a historical tilt reference, not a direct full-state benchmark; no focused unit-test suite was found in the repository tree. |

ISRI's [ismpc_walking](https://github.com/isri-aist/ismpc_walking) and [BaselineWalkingController](https://github.com/isri-aist/BaselineWalkingController) are walking controllers, not independent state-estimator implementations, so they are not ranked as estimator candidates.

## Suggested test order

1. **Start with MCValinor/WAIKO** for a humanoid-focused baseline. Add MCKineticsObserver if force/torque contact measurements and its additional model configuration are available.
2. **Run the Python estimator sweep** on a common robot/log to compare several filter families with less framework integration.
3. **Try the humanoid Python estimator** for recorded-log validation, while limiting metrics to outputs it exposes.
4. **Use hse_warp for parity**, and the ROS 2 C++ package if the test environment already provides ROS 2 Jazzy.

The supplied [`hse_benchmark`](https://github.com/5730289021-NN/hse_benchmark) repository was empty before this README and contains no shared dataset or executable harness yet.

## Make comparisons fair

Use the same robot model, timestamped joint positions/velocities, IMU frame and specific-force convention, foot contact/force signals, and initial base pose wherever each implementation permits. Align world and body frames before scoring. Compare only shared outputs (base position, orientation when exposed, and linear/angular velocity); assess HSE's joint-state outputs separately when another candidate does not estimate them.

For candidates that accept logs, prepare one synchronized recording with a reference trajectory and include static stance, walking/turning, contact switches, and a controlled contact/slip or sensor-dropout segment. Report position and velocity error, orientation error, drift over time/distance, and behavior around contact changes. This scan did not run those tests.
