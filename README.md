# Rep grader

Grade every rep of a workout from a short video, right in the browser.

Pick an exercise, enter your height and drop in a clip of up to 60 seconds. The page tracks 33 body points and your body outline on every frame, counts your reps, scores each one against common coaching standards and plays the set back with a live coaching panel: movement chart, bar speed, joint angles, rep checks and cues. You can save the coached playback as a video.

Exercises: squat, deadlift, bench press, overhead press, pull-up, push-up, bicep curl and row.

Everything runs in your browser. Your video is never uploaded anywhere.

## How it works

- Body tracking uses Google's [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) (Apache 2.0). The library loads from the jsDelivr CDN and the model from Google's model storage the first time, then your browser caches it.
- Reps and tempo come from the movement curve. Distances and speeds are scaled from your height using standard body proportions, so expect about ±10%.
- Angles are measured in the camera's view, so film side-on (pull-ups from straight in front or behind).

Not medical advice. Stop if anything hurts.
