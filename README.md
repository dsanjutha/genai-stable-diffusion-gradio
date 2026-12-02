## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:
To develop an AI-based image generation application that converts text descriptions into images using the Stable Diffusion model. The application provides a user-friendly Gradio interface where users can enter prompts and generate images easily.
### DESIGN STEPS:

#### STEP 1:
```
1.Import the required Python libraries such as Gradio, Requests, PIL, and Base64. 
2.Load the Hugging Face API key securely using a .env file. 
3.Configure the Stable Diffusion API endpoint.
```
#### STEP 2:
```
1.Create a function to accept text prompts from the user. 
2.Send the prompt to the Stable Diffusion model using the API.
3.Receive the generated image and convert it into PIL image format.
```
#### STEP 3:
```
1.Create an interactive interface using gr.Interface(). 
2.Add a textbox for entering image prompts.
3.Display the generated image in the output section.
4.Launch the application for user interaction.
```
### PROGRAM:
```java
import os
import gradio as gr
import requests
import io
import base64
from PIL import Image
from dotenv import load_dotenv

print("All libraries imported successfully!")
print("Gradio Version:", gr.__version__)

# Load Hugging Face API key
load_dotenv()

HF_API_KEY = os.getenv("HF_API_KEY")
API_URL = os.getenv("HF_API_TTI_BASE")

if not HF_API_KEY:
    raise ValueError("API key not found. Check your .env file.")

if not API_URL:
    raise ValueError("API endpoint not configured.")

print("Hugging Face API key loaded successfully!")

headers = {
    "Authorization": "Bearer " + HF_API_KEY
}

print("Stable Diffusion API configured successfully!")

# Image generation function
def generate_image(prompt):

    response = requests.post(
        API_URL,
        headers=headers,
        json={"inputs": prompt},
        timeout=180
    )

    response.raise_for_status()

    # Decode Base64 response
    data = response.json()

    if isinstance(data, str):
        image_data = base64.b64decode(data)
    else:
        raise ValueError("Unexpected API response format.")

    image = Image.open(io.BytesIO(image_data))

    return image

print("Image generation function created successfully!")

# Test image generation
prompt = "A majestic blue peacock with colorful sparkling feathers standing in a beautiful magical garden, highly detailed 3D digital art"

result = generate_image(prompt)

display(result)

# Create Gradio interface
demo = gr.Interface(
    fn=generate_image,
    inputs=gr.Textbox(
        label="Enter your prompt",
        placeholder="Describe the image you want to generate"
    ),
    outputs=gr.Image(label="Generated Image"),
    title="AI Image Generation using Stable Diffusion",
    description="Generate beautiful AI images using text prompts.",
    examples=[
        "A majestic blue peacock in a magical garden",
        "A cute white puppy playing in a flower garden",
        "A futuristic city with flying cars",
        "A beautiful princess in a fantasy castle"
    ],
    allow_flagging="never"
)

print("Gradio interface created successfully!")

# Launch application
demo.launch(share=True)
```

### OUTPUT:
<img width="1138" height="383" alt="image" src="https://github.com/user-attachments/assets/f11b33bb-4a87-4f1a-bbbe-553a8627e631" />

<img width="1195" height="395" alt="image" src="https://github.com/user-attachments/assets/aa5fe60b-ec02-4867-a4b8-5e1b92ed3100" />

<img width="1172" height="372" alt="image" src="https://github.com/user-attachments/assets/ffdf126e-6f48-4259-9183-1832dcb56439" />

<img width="1227" height="552" alt="image" src="https://github.com/user-attachments/assets/043053f8-45e3-47b6-bbf8-99d04bfd3b0e" />

### RESULT:
Thus, the prototype application for image generation was successfully designed and developed using the Stable Diffusion model and Gradio framework. The application accepts text prompts and generates corresponding AI images through an interactive user interface.
