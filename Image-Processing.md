## CNN Neural Network

####neural network CNN
#### identations were probelmatic
    from keras.preprocessing.image import img_to_array, load_img
    from sklearn.model_selection import train_test_split
    import numpy as np
    import os
    from keras.models import Sequential
    from keras.layers import Dense, Flatten

    def load_images(directory):
    images = []
    labels = []

    for img_file in os.listdir(directory):
        img_path = os.path.join(directory, img_file)
        if os.path.isfile(img_path):  
            image = load_img(img_path, color_mode='grayscale', target_size=(256, 256))
            image = img_to_array(image)
            image /= 255.0
            images.append(image)
            labels.append(1 if img_file.startswith('with') else 2 if img_file.startswith('without') else 0)

    return np.array(images), np.array(labels) # returns the two as numpy arra

    path_with_tumor = '/Users/behnam/python-projects/Neural Network/image_Tumor_brain/extraction_with_tumor'
    path_without_tumor = '/Users/behnam/python-projects/Neural Network/image_Tumor_brain/extraction_without_tumor'

# Load images with tumors
    X_with_tumor, y_with_tumor = load_images(path_with_tumor)

# Load images without tumors
    X_without_tumor, y_without_tumor = load_images(path_without_tumor)

# Splitting the data into 80% train and 20% test for both with and without tumor categories
    X_train_with, X_test_with, y_train_with, y_test_with = train_test_split(X_with_tumor, y_with_tumor, test_size=0.2, random_state=42)
    X_train_without, X_test_without, y_train_without, y_test_without = train_test_split(X_without_tumor, y_without_tumor, test_size=0.2, random_state=42)
#ratio of test to train is 0.2 here. y is the output and X is the input

# Combine datasets
    X_train = np.concatenate((X_train_with, X_train_without), axis=0)
    y_train = np.concatenate((y_train_with, y_train_without), axis=0)

    X_test = np.concatenate((X_test_with, X_test_without), axis=0)
    y_test = np.concatenate((y_test_with, y_test_without), axis=0)



# Define the neural network architecture
    model = Sequential()
    model.add(Flatten(input_shape=(256, 256, 1)))  # Assuming input image size is 256x256
    model.add(Dense(128, activation='relu'))
    model.add(Dense(1, activation='sigmoid'))  # Output layer, binary classification

# Compile the model
    model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])

# Fit the model to the training data
    model.fit(X_train, y_train, epochs=10, batch_size=32)

# The code runs correctly

<img width="612" alt="Running the code" src="https://github.com/mousavibehnam85/MRI-Machine-Learning/assets/154640858/0ecf5d80-eff4-46c4-ae7c-85495dcc87ab">
