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

Load each image from your training_data/<person_name> folder.

Convert to grayscale.

Detect face using haarcascade_frontalface_default.xml.

Crop the face and show it on the screen.

Press

Y → accept the face (used for training)

N → reject the face

Convert the face to 50 × 50 pixels and flatten it.

Store in data[] and target[].

Train a KNN model:

model = KNeighborsClassifier(n_neighbors=5)


Save the model:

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

▶ Running the Project
1️⃣ Train the Model
python train.py


During training:

Press Y → accept face

Press N → skip face

2️⃣ Test the Model
python test.py


👤 Author

Geethmila Jayasooriya
GitHub: https://github.com/Geethmilajayasooriya
