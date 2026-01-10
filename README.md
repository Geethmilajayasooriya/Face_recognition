# Face Recognition Project (OpenCV + KNN)

This project is a simple face recognition system built using **Python**, **OpenCV**, and a **K-Nearest Neighbors (KNN)** classifier.  
The system detects faces, crops them, trains a model, and finally predicts the identity of a person from test images.

---

## 🧠 Features

✔ Detect faces using Haarcascade  
✔ Capture training data manually (press **Y** to accept face, **N** to skip)  
✔ Train a **KNN classifier**  
✔ Save the trained model using `joblib`  
✔ Predict names from test images  
✔ Display bounding box + predicted name in test images  

---
🏗 How the Training Works

1. Load each image from your training_data/<person_name> folder.

2.Convert to grayscale.

3. Detect face using haarcascade_frontalface_default.xml.

4. Crop the face and show it on the screen.

5. Press

Y → accept the face (used for training)

N → reject the face

6. Convert the face to 50 × 50 pixels and flatten it.

7.Store in data[] and target[].

8. Train a KNN model:

model = KNeighborsClassifier(n_neighbors=5)


9. Save the model:

joblib.dump(model, "model.sav")


🧪 How Testing Works

Load the saved model

Detect faces in test_data

Crop and resize each detected face

Predict using:

result = model.predict(cropped_face)


Display:

bounding box

predicted name
