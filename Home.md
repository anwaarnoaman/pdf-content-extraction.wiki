# Sliding Window Image Processing

## Overview
This project processes images using a **sliding window technique** to:
1. **Visualize** windowed sections (green for normal, red for fully white areas).
2. **Remove** fully white sections and extract non-white regions.
3. **Save** both the **visualized** and **cropped** images.

---

## 🚀 Installation

Ensure you have Python and the required libraries installed:

```bash
pip install opencv-python numpy matplotlib
```

---

## 📂 Usage

1. **Prepare Images**  
   - Place the input image as `combined_image.jpg` in the working directory.  
   - The script processes this image by scanning and marking sliding windows.

2. **Run the script**  
   Execute the following command:

   ```bash
   python process_image.py
   ```

3. **Output Files**  
   - `visualized_image.jpg` → Image with marked sliding windows (green/red).  
   - `cropped_image_without_red_windows.jpg` → Extracted non-white sections.  

---

## 📸 Example

### **Original Image**
![Original Image](https://raw.githubusercontent.com/your-repo/main/images/original.jpg)

### **Visualized Image (Sliding Windows)**
![Visualized Image](https://raw.githubusercontent.com/your-repo/main/images/visualized.jpg)

### **Cropped Image (Without White Sections)**
![Cropped Image](https://raw.githubusercontent.com/your-repo/main/images/cropped.jpg)

---

## 🛠️ Code Snippet

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load image
image_path = "combined_image.jpg"
image = cv2.imread(image_path)

if image is None:
    raise ValueError(f"Failed to load image from {image_path}")

# Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Define sliding window parameters
window_height = 50
image_height, image_width = gray.shape

visualized_image = image.copy()
cropped_sections = []

# Process image with sliding window
for y in range(0, image_height - window_height, window_height):
    window_region = gray[y:y + window_height, :]

    if np.all(window_region >= 240):  # Fully white section
        color = (0, 0, 255)  # Red
    else:
        color = (0, 255, 0)  # Green
        cropped_sections.append(image[y:y + window_height, :])  # Keep non-white areas

    cv2.rectangle(visualized_image, (0, y), (image_width, y + window_height), color, 2)

# Save visualized image
cv2.imwrite("visualized_image.jpg", visualized_image)

# Concatenate non-white sections
if cropped_sections:
    cropped_image = np.vstack(cropped_sections)
    cv2.imwrite("cropped_image_without_red_windows.jpg", cropped_image)

# Display images
plt.figure(figsize=(10, 10))
plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(visualized_image, cv2.COLOR_BGR2RGB))
plt.title("Visualized Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(cropped_image, cv2.COLOR_BGR2RGB))
plt.title("Cropped Image")
plt.axis("off")

plt.show()
```

---

## 📌 Notes
- **Adjust `window_height`** if needed.
- White threshold (`240`) can be modified for better detection.
- Make sure images exist before running the script.

---

## 📧 Contact
For any queries, feel free to open an **issue** or contact **[Noaman Anwaar](mailto:anwaarnoaman@gmail.com)**.