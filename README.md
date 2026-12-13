## Prototype Development for Image Captioning Using the BLIP Model and Gradio Framework
#### Name: Rougith D
#### Register Number: 212225220087
### AIM:
To design and deploy a prototype application for image captioning by utilizing the BLIP image-captioning model and integrating it with the Gradio UI framework for user interaction and evaluation.

### PROBLEM STATEMENT:
The project aims to develop an image captioning application that automatically generates meaningful descriptions for uploaded images. It uses the BLIP model to understand the visual content and convert it into natural language. The application is developed using the Gradio framework to provide a simple and interactive interface. Users can upload an image and instantly view its generated caption. This demonstrates how AI can combine computer vision and natural language processing for image understanding.

### DESIGN STEPS:

#### STEP 1:
Configure the Hugging Face API and load the required environment variables and libraries for image processing.

#### STEP 2:
Convert the uploaded image into Base64 format and send it to the Hugging Face Image-to-Text model to generate a caption.

#### STEP 3:
Create a Gradio interface that allows users to upload an image and displays the generated caption.

### PROGRAM:

```py
import os
import io
import IPython.display
from PIL import Image
import base64 
from dotenv import load_dotenv, find_dotenv
_ = load_dotenv(find_dotenv()) # read local .env file
hf_api_key = os.environ['HF_API_KEY']

# Helper functions
import requests, json

#Image-to-text endpoint
def get_completion(inputs, parameters=None, ENDPOINT_URL=os.environ['HF_API_ITT_BASE']):
    headers = {
      "Authorization": f"Bearer {hf_api_key}",
      "Content-Type": "application/json"
    }
    data = { "inputs": inputs }
    if parameters is not None:
        data.update({"parameters": parameters})
    response = requests.request("POST",
                                ENDPOINT_URL,
                                headers=headers,
                                data=json.dumps(data))
    return json.loads(response.content.decode("utf-8"))

# image_url = "https://free-images.com/sm/9596/dog_animal_greyhound_983023.jpg"
image_url = "https://free-images.com/md/b436/1yorkshire_terrier_171701_640.jpg"
display(IPython.display.Image(url=image_url))
get_completion(image_url)

import gradio as gr 

def image_to_base64_str(pil_image):
    byte_arr = io.BytesIO()
    pil_image.save(byte_arr, format='PNG')
    byte_arr = byte_arr.getvalue()
    return str(base64.b64encode(byte_arr).decode('utf-8'))

def captioner(image):
    base64_image = image_to_base64_str(image)
    result = get_completion(base64_image)
    return result[0]['generated_text']

gr.close_all()
demo = gr.Interface(fn=captioner,
                    inputs=[gr.Image(label="Upload image", type="pil")],
                    outputs=[gr.Textbox(label="Caption")],
                    title="Image Captioning with BLIP",
                    description="Caption any image using the BLIP model",
                    allow_flagging="never",
                    examples=["https://free-images.com/md/7497/cherry_tree_blossom_2007.jpg", "https://free-images.com/md/da3b/lake_minnewanka_11092005.jpg"])

demo.launch(share=True, server_port=int(os.environ['PORT1']))
```

### OUTPUT:
<img width="1025" height="420" alt="{0A20BDFA-CD4A-4339-9A97-820A57B8B6EA}" src="https://github.com/user-attachments/assets/3ecf11e9-40aa-483d-ad85-ed55d1ebe3f0" />


### RESULT:
The Image Captioning application successfully generates an accurate text description for the uploaded image and displays the generated caption through the Gradio interface.
