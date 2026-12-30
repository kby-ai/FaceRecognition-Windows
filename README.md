<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Recognition SDK for Windows (Python)

This repository demonstrates face recognition in Python using the KBY-AI Server SDK for Windows. It extracts face features and compares two faces, using either image files or base64-encoded images.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/face-recognition)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Server) Features

  | Face Liveness Detection      | Face Recognition (this repository) |
  |------------------|------------------|
  | Face Detection        | <b>Face Detection</b>    |
  | Face Liveness Detection        | <b>Face Recognition (Face Matching)</b>    |
  | Pose Estimation        | <b>Pose Estimation</b>    |
  | 68-Point Face Landmark Detection        | <b>68-Point Face Landmark Detection</b>    |
  | Face Quality Calculation        | <b>Face Quality Calculation</b>        |
  | Face Occlusion Detection        | <b>Face Occlusion Detection</b>        |
  | Eye Closure Detection        | <b>Eye Closure Detection</b>       |
  | Mouth Opening Check        | <b>Mouth Opening Check</b>        |

### Face SDK (Server) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | 1        | [Face Liveness Detection - Linux](https://github.com/kby-ai/FaceLivenessDetection-Docker)    | Face Liveness Detection |
  | 2        | [Face Liveness Detection - Windows](https://github.com/kby-ai/FaceLivenessDetection-Windows)    | Face Liveness Detection |
  | 3        | [Face Liveness Detection - C#](https://github.com/kby-ai/FaceLivenessDetection-CSharp-.Net)    | Face Liveness Detection |
  | 4        | [Face Recognition - Linux](https://github.com/kby-ai/FaceRecognition-Docker)    | Face Recognition |
  | ➡️        | <b>[Face Recognition - Windows](https://github.com/kby-ai/FaceRecognition-Windows)</b>    | <b>Face Recognition</b> |
  | 6        | [Face Recognition - C#](https://github.com/kby-ai/FaceRecognition-CSharp-.NET)    | Face Recognition |

> Looking for the mobile version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Try the API

### Online Demo

Test the SDK with your own images in the [KBY-AI online demo](https://web.kby-ai.com).

  ![Windows face recognition example](https://github.com/kby-ai/FaceRecognition-Docker/assets/125717930/a7aa607c-8c40-4ef0-9592-7332c97457ca)

### Postman

  You can test the API with Postman using these endpoints:
  - Image file: send a `POST` request to `http://18.221.33.238:8081/compare_face`.
  - Base64-encoded image: send a `POST` request to `http://18.221.33.238:8081/compare_face_base64`.

    Download the [Postman collection](https://github.com/kby-ai/FaceRecognition-Docker/tree/main/postman/kby-ai-face.postman_collection.json) to get started quickly.

    ![Windows face recognition example](https://github.com/kby-ai/FaceRecognition-Docker/assets/125717930/dce48454-6d41-46f0-9623-b26bec103616)

## SDK License

This SDK requires a license for each machine it runs on.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/FaceRecognition-Windows/blob/6090da85e684cc699bd4a8c45e9b986ef2a91aac/test.py#L19-L34

To request a license, send us the machine code returned by the `getMachineCode` function:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

> `facesdk2.dll` is not included in this repository. Contact us to request the SDK library (`.dll`).

### 1. System Requirements

  - CPU: 2 cores or more (Recommended: 2 cores)
  - RAM: 4 GB or more (Recommended: 8 GB)
  - HDD: 4 GB or more (Recommended: 8 GB)
  - OS: Windows 7 or later
  - Dependencies: OpenVINO™ Runtime 2022.3, ncnn runtime (20220721) or later, Vulkan SDK runtime (1.3.250)

### 2. Setup and Test

  - Clone the repository:
    ```bash
    git clone https://github.com/kby-ai/FaceRecognition-Windows.git
    ```
  - Download the [model files from Google Drive](https://drive.google.com/file/d/19vA7ZOlo19BcW8v4iCoCGahUEbgKCo48/view?usp=sharing) and unzip them.

  - Run the Python script:
    ```bash
    python test.py
    ```
  - Send us the machine code to receive your license key.

    Then replace the contents of `license.txt` with the license key you received, and run the Python script again.

    ![Windows face recognition example](https://github.com/kby-ai/FaceLivenessDetection-Windows/assets/125717930/345cb742-cef3-43b4-b46a-c84c94087826)

    ![Windows face recognition example](https://github.com/kby-ai/FaceLivenessDetection-Windows/assets/125717930/0069fcd9-c35b-4020-ade9-7dced03918d2)

## About SDK

### 1. Initializing the SDK

**Step 1**

  Get the machine code and use it to request a license.
  ```python
  machineCode = getMachineCode()
  print("machineCode: ", machineCode.decode('utf-8'))
  ```

**Step 2**

  Activate the SDK with the license you received.
  ```python
  setActivation(license.encode('utf-8'))
  ```  
  Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 3**

  After activation, initialize the SDK.
  ```python
  initSDK("data".encode('utf-8'))
  ```
  The parameter is the path to the model.

  Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### 2. Enumerations and Structures

  - SDK_ERROR

    Return values of the `initSDK` and `setActivation` functions.

    | Feature| Value | Name |
    |------------------|------------------|------------------|
    | Successful activation or initialization        | 0    | SDK_SUCCESS |
    | License key error        | -1    | SDK_LICENSE_KEY_ERROR |
    | App ID error (not used in the server SDK)       | -2    | SDK_LICENSE_APPID_ERROR |
    | License expiration        | -3    | SDK_LICENSE_EXPIRED |
    | Not activated      | -4    | SDK_NO_ACTIVATED |
    | Failed to initialize SDK       | -5    | SDK_INIT_ERROR |

- FaceBox

    The output of the face detection function.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Face rectangle        | int    | x1, y1, x2, y2 |
    | Face angles (-45 ~ 45)        | float    | yaw, roll, pitch |
    | Face quality (0 ~ 1)        | float    | face_quality |
    | Face luminance (0 ~ 255)       | float    | face_luminance |
    | Eye distance (pixels)       | float    | eye_dist |
    | Eye closure (0 ~ 1)       | float    | left_eye_closed, right_eye_closed |
    | Face occlusion (0 ~ 1)       | float    | face_occlusion |
    | Mouth opening (0 ~ 1)       | float    | mouth_opened |
    | 68-point facial landmarks        | float [68 * 2]    | landmarks_68 |
    | Face templates        | unsigned char [2048]    | templates |

    > 68-point facial landmarks

    <img alt="68-point facial landmark diagram" src="https://user-images.githubusercontent.com/125717930/235560305-ee1b6a39-5dab-4832-a214-732c379cabfd.png" width=500/>

### 3. APIs

  - Face Detection

    A single function detects faces and returns face orientation (yaw, roll, pitch), face quality, facial occlusion, eye closure, mouth opening, and facial landmarks.

    Example:

    ```python
    faceBoxes = (FaceBox * maxFaceCount)()
    faceCount = faceDetection(image_np, image_np.shape[1], image_np.shape[0], faceBoxes, maxFaceCount)
    ```

    Parameters:

    * Byte array of the RGB image buffer.
    * Width of the image.
    * Height of the image.
    * The `FaceBox` array allocated with `maxFaceCount` for storing the detected faces.
    * Maximum number of `FaceBox` objects.

    It returns the number of detected faces.

  - Create Template

    This function creates a face template from RGB data. Use templates to compare two faces.

    Example:

    ```python    
    templateExtraction(image_np1, image_np1.shape[1], image_np1.shape[0], faceBoxes1[0])
    ```

    Parameters:

    * Byte array of the RGB image buffer.
    * Width of the image.
    * Height of the image.
    * The `FaceBox` object obtained from the `faceDetection` function.

    It returns `0` on success and `-1` on failure.

  - Calculate Similarity

    The `similarityCalculation` function compares two face templates.

    ```python
    similarity = similarityCalculation(faceBoxes1[0].templates, faceBoxes2[0].templates)
    ```

    It returns a similarity score that indicates how likely it is that both templates belong to the same person.

### 4. Thresholds

  Default thresholds:

  https://github.com/kby-ai/FaceRecognition-Windows/blob/6090da85e684cc699bd4a8c45e9b986ef2a91aac/test.py#L14-L16
