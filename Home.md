Welcome to the MRI-Machine-Learning wiki!

This code is written in Jupyter. The first section accesses the image files. There are 2 5*10 arrays of affected and un-affected brain MRI images. It extracts all the 100 images into two directories: "extraction_with_tumor" and "extraction_without_tumor". This section of the code is as follow:

# Start of the code
m=1
from PIL import Image
import os

def extract_and_save_images(image_path, output_directory, num_rows=5, num_cols=10):
    # Create the output directory or clear its contents if it exists
    if os.path.exists(output_directory):
        for file in os.listdir(output_directory): #os.listdir() function in Python is used to obtain a list of filenames in a specified directory. 
            file_path = os.path.join(output_directory, file)
            if os.path.isfile(file_path):
                os.remove(file_path)
    else:
        os.makedirs(output_directory)

# If the directory already exists, it will not raise an error, but if any part of the path already exists as a file, it will raise an OSError.               

    # Load the image
    img = Image.open(image_path).convert('L')  # Convert to grayscale

    # Calculate the width and height of each extracted image
    width, height = img.size
    image_width = width // num_cols
    image_height = height // num_rows

    # Extract and save each image separately
    count = 1
    for i in range(num_rows):
        for j in range(num_cols):
            left = j * image_width
            top = i * image_height
            right = left + image_width
            bottom = top + image_height

            # Extract the region containing the image content
            extracted_image = img.crop((left, top, right, bottom))

            # Save the extracted image to the appropriate directory
            output_path = os.path.join(output_directory, f'image_{count}.png')
#f'image_{count}.png' is a formatted string using an f-string (formatted string literal). This creates a filename that includes a placeholder {count}            
           
            extracted_image.save(output_path)

            count += 1

# Define paths and directories
directory = '/Users/behnam/python-projects/Neural Network/image_Tumor_brain'
with_tumor_filename = 'with_tumor.png'
without_tumor_filename = 'without_tumor.png'

with_tumor_path = os.path.join(directory, with_tumor_filename)
without_tumor_path = os.path.join(directory, without_tumor_filename)

output_directory_with_tumor = os.path.join(directory, 'extraction_with_tumor')
output_directory_without_tumor = os.path.join(directory, 'extraction_without_tumor')

# One of the 5*10 MRI arrays is shown below:

<img width="613" alt="With_Tumor" src="https://github.com/mousavibehnam85/MRI-Machine-Learning/assets/154640858/e53854e2-1cf4-44cf-860a-b4c1176491aa">



# Extract and save images to respective directories
extract_and_save_images(with_tumor_path, output_directory_with_tumor)
extract_and_save_images(without_tumor_path, output_directory_without_tumor)

# After the extraction:

<img width="612" alt="MRI-Extraction" src="https://github.com/mousavibehnam85/MRI-Machine-Learning/assets/154640858/a1773b80-05e6-4517-9e79-a548793d58a3">

