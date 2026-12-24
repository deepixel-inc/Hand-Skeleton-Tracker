# Hand Skeleton Tracker

**Accurate hand landmarks for egocentric scenes.**

Deepixel Hand Skeleton Tracker SDK detects hands and estimates 21 hand landmarks with left/right handedness from images. It supports first-person hand gestures and hand–object interactions, providing hand pose information for applications such as smart-glasses interaction.

Selected examples of first-person gestures and hand–object interactions. Each image shows **Deepixel (left)** and **MediaPipe Lite (right)** on the same input, using the same skeleton colors. Left/Right labels indicate each model's predicted handedness.

The input scenes are AI-generated; skeletons and handedness labels are actual model predictions. These examples have no ground-truth annotations and illustrate qualitative differences, separately from the benchmark scores below.

![Deepixel and MediaPipe Lite hand landmark predictions during smartphone interaction](docs/images/wide_angle_smartphone_and_two_hands.jpg)

![Index-finger gesture from a smart-glasses-style viewpoint](docs/images/smart_glasses_pov_right_hand_tap.jpg)

![Forward-pointing hand in a workshop, with model-predicted handedness](docs/images/right_hand_pointing_at_workshop.jpg)

![V-sign hand landmark comparison in an office](docs/images/right_hand_v_sign_in_office.jpg)

![Open-palm and pinch poses with model-predicted handedness](docs/images/open_hand_and_pinch_above_table.jpg)

![Hand landmark comparison with fingers partially hidden by a mug](docs/images/hand_holding_mug_at_wooden_desk.jpg)

## Performance

### 1. Speed

> **Note:** GPU Usage is **0%** (Only CPU Inference is used).

<table>
  <thead>
    <tr>
      <th align="center" rowspan="2">Device</th>
      <th align="center" rowspan="2">Model</th>
      <th align="center" colspan="2">Palm detection</th>
      <th align="center" colspan="2">Hand landmark</th>
    </tr>
    <tr>
      <th align="center">Inference time (ms)</th>
      <th align="center">CPU usage (%)</th>
      <th align="center">Inference time (ms/hand)</th>
      <th align="center">CPU usage (%)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2" align="left" valign="middle">Galaxy Fold3<br/><sub>Snapdragon 888</sub></td>
      <td align="left"><strong>Deepixel</strong></td>
      <td align="right"><strong>5.83 ms</strong><br/><sub>⚡ 2.37× faster</sub></td>
      <td align="right"><strong>2.38%</strong><br/><sub>↓ 58.2% lower</sub></td>
      <td align="right"><strong>5.69 ms</strong><br/><sub>⚡ 1.15× faster</sub></td>
      <td align="right"><strong>2.33%</strong><br/><sub>↓ 14.7% lower</sub></td>
    </tr>
    <tr>
      <td align="left">MediaPipe Lite</td>
      <td align="right">13.79 ms</td>
      <td align="right">5.69%</td>
      <td align="right">6.56 ms</td>
      <td align="right">2.73%</td>
    </tr>
    <tr>
      <td rowspan="2" align="left" valign="middle">Galaxy S22<br/><sub>Snapdragon 8 Gen 1</sub></td>
      <td align="left"><strong>Deepixel</strong></td>
      <td align="right"><strong>4.89 ms</strong><br/><sub>⚡ 2.59× faster</sub></td>
      <td align="right"><strong>2.40%</strong><br/><sub>↓ 61.4% lower</sub></td>
      <td align="right"><strong>4.63 ms</strong><br/><sub>⚡ 1.39× faster</sub></td>
      <td align="right"><strong>2.29%</strong><br/><sub>↓ 27.1% lower</sub></td>
    </tr>
    <tr>
      <td align="left">MediaPipe Lite</td>
      <td align="right">12.66 ms</td>
      <td align="right">6.21%</td>
      <td align="right">6.42 ms</td>
      <td align="right">3.14%</td>
    </tr>
    <tr>
      <td rowspan="2" align="left" valign="middle">iPhone 12 Pro<br/><sub>A14 Bionic</sub></td>
      <td align="left"><strong>Deepixel</strong></td>
      <td align="right"><strong>4.18 ms</strong><br/><sub>⚡ 2.70× faster</sub></td>
      <td align="right"><strong>2.15%</strong><br/><sub>↓ 63.1% lower</sub></td>
      <td align="right"><strong>3.56 ms</strong><br/><sub>⚡ 1.50× faster</sub></td>
      <td align="right"><strong>1.84%</strong><br/><sub>↓ 32.8% lower</sub></td>
    </tr>
    <tr>
      <td align="left">MediaPipe Lite</td>
      <td align="right">11.30 ms</td>
      <td align="right">5.82%</td>
      <td align="right">5.33 ms</td>
      <td align="right">2.74%</td>
    </tr>
    <tr>
      <td rowspan="2" align="left" valign="middle">iPhone 14 Pro<br/><sub>A16 Bionic</sub></td>
      <td align="left"><strong>Deepixel</strong></td>
      <td align="right"><strong>3.64 ms</strong><br/><sub>⚡ 2.71× faster</sub></td>
      <td align="right"><strong>1.88%</strong><br/><sub>↓ 62.8% lower</sub></td>
      <td align="right"><strong>3.12 ms</strong><br/><sub>⚡ 1.67× faster</sub></td>
      <td align="right"><strong>1.60%</strong><br/><sub>↓ 33.6% lower</sub></td>
    </tr>
    <tr>
      <td align="left">MediaPipe Lite</td>
      <td align="right">9.85 ms</td>
      <td align="right">5.06%</td>
      <td align="right">5.22 ms</td>
      <td align="right">2.41%</td>
    </tr>
  </tbody>
</table>

Speedup is calculated as MediaPipe Lite inference time divided by Deepixel inference time on the same device, separately for each model stage. CPU usage reduction is calculated as (MediaPipe Lite − Deepixel) / MediaPipe Lite × 100, on the same device and model stage.

Performance was measured on each device using Deepixel’s [in-house benchmarking app](https://github.com/deepixel-inc/TFLite-Profiler-App-Public). Inference time reflects only internal model execution, excluding preprocessing and postprocessing.

Deepixel TFLite Profiler for Android (v1.0.0): [arm64-v8a APK](https://github.com/deepixel-inc/TFLite-Profiler-App-Public/releases/download/v1.0.0/Deepixel-TFLite-Profiler-arm64-v8a.apk) · [armeabi-v7a APK](https://github.com/deepixel-inc/TFLite-Profiler-App-Public/releases/download/v1.0.0/Deepixel-TFLite-Profiler-armeabi-v7a.apk).

Deepixel TFLite Profiler for iOS: [Join the TestFlight beta](https://testflight.apple.com/join/xm2pMVJj).

<!-- TODO: Fill measurements for each model stage and document the actual device/OS, input resolution, backend, thread count, warm-up and averaging method, timing scope, and CPU usage measurement method. -->

### 2. Accuracy

Deepixel achieves a **20.37 percentage-point improvement in PCK@diag0.05** over MediaPipe Lite on the evaluated egocentric test set.

<table>
  <thead>
    <tr>
      <th>Test dataset</th>
      <th>Model</th>
      <th>PCK@10px ↑</th>
      <th>PCK@20px ↑</th>
      <th>PCK@diag0.05 ↑</th>
      <th>Mean error (px) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">OneHand10K<br/><sub>1,703 images</sub></td>
      <td><strong>Deepixel</strong></td>
      <td align="right"><strong>51.56%</strong></td>
      <td align="right"><strong>71.46%</strong></td>
      <td align="right"><strong>69.60%</strong></td>
      <td align="right"><strong>16.64</strong></td>
    </tr>
    <tr>
      <td>MediaPipe Lite</td>
      <td align="right">46.96%</td>
      <td align="right">62.80%</td>
      <td align="right">61.23%</td>
      <td align="right">16.82</td>
    </tr>
    <tr>
      <td rowspan="2">HINT EPICK<br/><sub>1,906 images</sub></td>
      <td><strong>Deepixel</strong></td>
      <td align="right">14.24%</td>
      <td align="right"><strong>34.75%</strong></td>
      <td align="right"><strong>75.48%</strong></td>
      <td align="right"><strong>96.48</strong></td>
    </tr>
    <tr>
      <td>MediaPipe Lite</td>
      <td align="right"><strong>14.75%</strong></td>
      <td align="right">31.05%</td>
      <td align="right">55.11%</td>
      <td align="right">107.25</td>
    </tr>
  </tbody>
</table>

PCK measures the percentage of annotated keypoints within the stated threshold. **diag0.05** uses 5% of the full evaluation image diagonal. Missing predictions count as failures. Mean error averages finite matched coordinates only and excludes missing predictions. Pixel errors depend on image resolution and should not be compared across datasets.

Image-diagonal normalization is used because the available hand ground-truth annotations are incomplete, preventing a reliable, consistent hand-size reference across samples. Only annotated keypoints are scored. These image-normalized scores are not directly comparable with PCK normalized by hand bounding boxes or anatomical distances. The relative tolerance also depends on how much of the image the hand occupies.
