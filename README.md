# Image Generation & Editing Bot with Telegram and n8n

An AI-powered Telegram bot built using **n8n** that allows users to generate new images from text prompts and edit existing images using natural language instructions.

The workflow integrates Telegram, Google Gemini, and OpenAI image generation capabilities to provide a simple conversational image creation and editing experience.

## Features

- **AI Image Generation:** Generate images using simple text prompts sent through Telegram.
- **AI Image Editing:** Upload an existing photo and describe the changes you want to make.
- **Prompt Enhancement:** Google Gemini enhances user instructions into detailed image-generation prompts.
- **Photo Preservation:** When editing an image, the workflow instructs the AI to preserve the original person's face, body, pose, clothing, background, and lighting.
- **Conversational Memory:** Maintains a short conversation history using n8n Simple Memory.
- **Telegram Integration:** Receive generated and edited images directly in Telegram.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Telegram Bot API | User interaction and image delivery |
| Google Gemini 2.5 Flash | AI prompt enhancement |
| OpenAI GPT-Image-2 | Image generation and editing |
| n8n AI Agent | Processes user instructions |
| Simple Memory | Maintains conversation context |

## Workflow Architecture

The workflow follows two main execution paths:

### 1. Image Generation

1. User sends a text prompt through Telegram.
2. Telegram Trigger receives the message.
3. The `Has photo?` node checks whether an image is attached.
4. If no image is attached, the AI Agent processes the text prompt.
5. Google Gemini enhances the prompt into a detailed image-generation instruction.
6. OpenAI GPT-Image-2 generates the image.
7. The Telegram bot sends the generated image back to the user.

### 2. Image Editing

1. User uploads an image through Telegram.
2. The Telegram Trigger receives the image.
3. The `Has photo?` node identifies the attached image.
4. The `Download photo` node downloads the original image.
5. OpenAI GPT-Image-2 edits the uploaded image according to the user's caption.
6. The workflow sends the edited image back through Telegram.

## Workflow Diagram

```text
              Telegram Trigger
                     |
                 Has Photo?
                 /        \
               Yes         No
                |           |
          Download Photo  AI Agent
                |           |
           Edit Photo   Gemini 2.5
                |       Prompt Enhancement
                |           |
                |      Generate Image
                |           |
                +-----+-----+
                      |
               Send Photo Message
                      |
                  Telegram
```

## Prerequisites

Before setting up the project, make sure you have:

- An active n8n instance (cloud or self-hosted).
- A Telegram account.
- A Telegram bot created using BotFather.
- Google Gemini API credentials.
- OpenAI API credentials with access to GPT-Image-2.

## Installation & Setup

### Step 1: Clone or Download the Project

Download the workflow JSON file from this repository.

### Step 2: Import Workflow into n8n

1. Open your n8n dashboard.
2. Navigate to Workflows.
3. Click **Import from File**.
4. Select the downloaded JSON workflow.
5. Open the imported workflow.

### Step 3: Configure Telegram Credentials

1. Create a Telegram bot using [BotFather](https://t.me/BotFather).
2. Copy your bot token.
3. Open the Telegram Trigger node in n8n.
4. Add your Telegram API credentials.
5. Configure the Telegram nodes with the same credentials.

### Step 4: Configure Google Gemini

1. Obtain an API key from [Google AI Studio](https://aistudio.google.com/).
2. Open the Google Gemini Chat Model node.
3. Configure your Google Gemini API credentials.
4. Ensure the selected model is `gemini-2.5-flash`.

### Step 5: Configure OpenAI

1. Obtain an OpenAI API key.
2. Configure OpenAI credentials in n8n.
3. Open the image generation and editing nodes.
4. Ensure the selected image model is `gpt-image-2`.

### Step 6: Activate the Workflow

1. Save the workflow.
2. Activate it in n8n.
3. Open your Telegram bot.
4. Start sending text prompts or images.

## 💬 How to Use

### Generate an Image

Send a text prompt to your Telegram bot.

**Example:**

```text
Create a futuristic city with flying cars,
neon lights, and beautiful architecture.
```

The AI Agent enhances the prompt, and OpenAI generates the image.

### Edit an Existing Image

1. Upload a photo to your Telegram bot.
2. Add a caption describing the desired modification.

**Example instructions:**

- Change the shirt color to blue.
- Replace the background with a beach.
- Add a cinematic lighting effect.
- Change the background to a modern office.

The bot processes the uploaded image and returns the edited version.

## AI Components

**Google Gemini 2.5 Flash**

Used by the AI Agent to:
- Understand user instructions.
- Enhance text-to-image prompts.
- Generate concise image-editing instructions when a photo is attached.

**OpenAI GPT-Image-2**

Used for:
- Generating images from enhanced prompts.
- Editing user-uploaded images according to requested changes.

## Security Notes

- Never upload API keys or bot tokens to a public GitHub repository.
- Configure credentials securely using n8n credentials.
- Avoid sharing workflow exports containing sensitive information.
- Review credential references before sharing the workflow JSON.

## Important Notes

- Image generation and editing require valid API credentials and available API usage credits.
- The Telegram bot must be active to receive messages.
- Image editing depends on the uploaded image and the user's caption.
- The workflow uses a conversation memory window of 10 interactions.
- Actual image generation and editing capabilities depend on the configured model and API access.

## Future Improvements

- Support multiple image-generation styles.
- Add image resolution and aspect-ratio selection.
- Add image generation history.
- Support multiple AI image models.
- Add user-specific preferences and settings.
- Implement error handling and usage tracking.

## Project Information

**Project Name:** Image Generation Bot with Telegram  
**Platform:** n8n  
**Category:** AI Automation / Generative AI  
**Primary Use Case:** AI Image Generation and Editing

---

⭐ If you find this project useful, consider giving the repository a star!
