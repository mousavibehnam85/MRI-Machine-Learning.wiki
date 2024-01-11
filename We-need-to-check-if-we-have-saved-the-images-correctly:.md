In the section section of the Jupyter Notebook code we plotted the images saved into two directories in first part.

## Checking if the images were saved correctly

from PIL import Image
import os
import matplotlib.pyplot as plt

def display_all_extracted_images(extracted_directory):
    # Get a list of extracted image filenames
    extracted_images = [filename for filename in os.listdir(extracted_directory) if filename.endswith('.png')]

    # Display all extracted images
    num_images = len(extracted_images)
    num_rows = (num_images + 4) // 5  # Display 5 images per row
    fig, axes = plt.subplots(num_rows, 5, figsize=(15, 15)) #subplots(num_rows, num_columns, fig size)
#here axes is a numpy value that has value of (num_rows, num_columns)
    
    for i, image_file in enumerate(extracted_images):
#enumerate(extracted_images) iterates through the extracted_images sequence (presumably a list or another iterable containing image file names or paths).         
#i contains the index of the current item, and image_file contains the actual item itself        
        
        img_path = os.path.join(extracted_directory, image_file)
        img = Image.open(img_path)
        row = i // 5
        col = i % 5  #% is the modulo operator, which returns the remainder of the division of i by 5
        axes[row, col].imshow(img, cmap='gray')
        axes[row, col].axis('on')

    plt.tight_layout()
    plt.show()
# This is one the 5*10 cancerous brain MRI arrays:

<img width="613" alt="With_Tumor" src="https://github.com/mousavibehnam85/MRI-Machine-Learning/assets/154640858/c14d8beb-c74d-46b1-9809-4caf85013236">


# Define the directory containing the extracted images
    directory = '/Users/behnam/python-projects/Neural Network/image_Tumor_brain'
    extracted_with_tumor_directory = os.path.join(directory, 'extraction_with_tumor')
    extracted_without_tumor_directory = os.path.join(directory, 'extraction_without_tumor')

# Display all extracted images from both 'with_tumor' and 'without_tumor' directories
    print("Extracted images from 'with_tumor' directory:")
    display_all_extracted_images(extracted_with_tumor_directory)

    print("Extracted images from 'without_tumor' directory:")
    display_all_extracted_images(extracted_without_tumor_directory)


<img width="1126" alt="Screen Shot 2024-01-10 at 6 32 16 PM" src="https://github.com/mousavibehnam85/MRI-Machine-Learning/assets/154640858/e4e6f93b-4d7b-4bf5-bd2f-f53dd99ec5cc">
