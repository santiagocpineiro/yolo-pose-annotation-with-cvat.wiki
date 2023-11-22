## Annotation Process using CVAT

### Overview
The `annotations.xml` file contains all dataset annotations in CVAT format, which includes specific requirements for object annotation. Each object within an `<image>` tag in this file is defined by its bounding box (`<box>`) and keypoints (`<skeleton>`). To effectively use these annotations, it's essential to add custom node attributes for each object.

### Required Custom Attributes
For every annotated object, you need to create custom attributes within the XML structure. These attributes are crucial for identifying objects and their classes within images:

- `id`: This attribute uniquely identifies an object within an image. It is essential when there are multiple instances of the same object type (e.g., several mice in one image). Example: `<attribute name="id">1</attribute>`.
- `class`: This attribute specifies the class of the detected object. Example: `<attribute name="class">mouse</attribute>`.

Additionally, if any keypoints of an object are not visible, the 'occluded' attribute of the `<points>` tag should be set to `1`.

### Step-by-Step Annotation Guide

#### 1. Create a Project on CVAT
Start by creating a project on [CVAT](https://www.cvat.ai/). 

#### 2. Setting Up Project Structure
Once your project is created, set up the following structure:

**Structure Example:**

![Structure Example](https://github.com/santiagocpineiro/yolo-pose-annotation-with-cvat/assets/146624605/3e909457-9eb0-4068-99dd-cc9a7df66421)

#### 3. Define Attributes for Labels and Skeletons
For each label and skeleton within your project, create the following attributes:

**Attributes Setup:**

![Attributes Setup](https://github.com/santiagocpineiro/yolo-pose-annotation-with-cvat/assets/146624605/325fee46-da6d-4bd1-a0e1-2de319da9a74)

#### 4. Use the 'Occluded' Option
Mark keypoints as 'occluded' when necessary:

**Occluded KeyPoint Example:**

![Occluded KeyPoint](https://github.com/santiagocpineiro/yolo-pose-annotation-with-cvat/assets/146624605/7b560f04-a826-471a-8626-a821a3acabea)

