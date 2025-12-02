# HeyGen Video Creation API

**Official Documentation**: https://docs.heygen.com/docs/create-video

## Overview

HeyGen API enables creation of personalized avatar videos with AI-generated avatars and voices. This API is ideal for education, entertainment, and marketing applications, allowing users to create engaging video content programmatically.

## Getting Started

### Authentication
All API requests require an API key in the header:
```bash
X-Api-Key: <your-api-key>
```

### Base URL
```
https://api.heygen.com
```

## Core Workflow

The video creation process follows these steps:

1. **Get available avatars and voices**
2. **Generate video with selected avatar and voice**
3. **Check video generation status**
4. **Download completed video**

## Key Endpoints

### 1. List Avatars
**GET** `/v2/avatars`

Retrieves available avatars including instant avatars.

```bash
curl --request GET \
     --url https://api.heygen.com/v2/avatars \
     --header 'Accept: application/json' \
     --header 'X-Api-Key: <your-api-key>'
```

**Response Structure:**
```json
{
  "error": null,
  "data": {
    "avatars": [
      {
        "avatar_id": "<avatar_id>",
        "avatar_name": "My Instant Avatar",
        "gender": "male",
        "preview_image_url": "<preview_image_url>",
        "preview_video_url": "<preview_video_url>"
      }
    ]
  }
}
```

### 2. List Voices
**GET** `/v2/voices`

Retrieves available voice options with different languages and genders.

```bash
curl --request GET \
     --url https://api.heygen.com/v2/voices \
     --header 'Accept: application/json' \
     --header 'X-Api-Key: <your-api-key>'
```

**Response Structure:**
```json
{
  "error": null,
  "data": {
    "voices": [
      {
        "voice_id": "26b2064088674c80b1e5fc5ab1a068ec",
        "language": "English",
        "gender": "male",
        "name": "Rex",
        "preview_audio": "https://resource.heygen.ai/text_to_speech/...",
        "support_pause": false,
        "emotion_support": true,
        "support_interactive_avatar": true
      }
    ]
  }
}
```

### 3. Generate Video
**POST** `/v2/video/generate`

Creates an avatar video with specified avatar, voice, and text content.

```bash
curl -X POST https://api.heygen.com/v2/video/generate \
-H 'X-Api-Key: <your-api-key>' \
-H 'Content-Type: application/json' \
-d '{
  "video_inputs": [
    {
      "character": {
        "type": "avatar",
        "avatar_id": "Lina_Dress_Sitting_Side_public",
        "avatar_style": "normal"
      },
      "voice": {
        "type": "text",
        "input_text": "Welcome to the HeyGen API!",
        "voice_id": "119caed25533477ba63822d5d1552d25",
        "speed": 1.1
      }
    }
  ],
  "dimension": {
    "width": 1280,
    "height": 720
  }
}'
```

**Response:**
```json
{
  "error": null,
  "data": {
    "video_id": "<video_id>"
  }
}
```

### 4. Check Video Status
**GET** `/v1/video_status.get?video_id=<video_id>`

Monitors video generation progress and retrieves download URL when complete.

```bash
curl --request GET \
     --url https://api.heygen.com/v1/video_status.get?video_id=<video_id> \
     --header 'Accept: application/json' \
     --header 'X-Api-Key: <your-api-key>'
```

**Completed Response:**
```json
{
  "code": 100,
  "data": {
    "status": "completed",
    "video_url": "<video_url>",
    "thumbnail_url": "<thumbnail_url>",
    "gif_url": "<gif_url>",
    "caption_url": "<caption_url>",
    "duration": 1.234
  },
  "message": "Success"
}
```

## Important Limitations & Considerations

### Text Input Limits
- Maximum 1,500 characters per text input
- Longer content requires breaking into segments

### Resolution Limits
- Free API plan: Maximum 720p resolution
- Paid plans: Higher resolutions available

### Video URL Expiration
- Generated video URLs expire in **7 days**
- URLs are regenerated each time status endpoint is called
- Download videos promptly for permanent storage

### Status Values
- `pending`: Video queued for processing
- `waiting`: Video in processing queue
- `processing`: Video currently being generated
- `completed`: Video ready for download
- `failed`: Generation failed (check error details)

## Voice Customization Options

Voice parameters can be adjusted:
- `speed`: Playback speed (e.g., 1.1 for 110% speed)
- `pitch`: Voice pitch adjustment
- `emotion_support`: Some voices support emotional variations

## Suggested Implementation Pattern

```javascript
// 1. Get available resources
const avatars = await fetch('/v2/avatars', { headers: { 'X-Api-Key': apiKey }});
const voices = await fetch('/v2/voices', { headers: { 'X-Api-Key': apiKey }});

// 2. Generate video
const generation = await fetch('/v2/video/generate', {
  method: 'POST',
  headers: { 'X-Api-Key': apiKey, 'Content-Type': 'application/json' },
  body: JSON.stringify({
    video_inputs: [{
      character: { type: 'avatar', avatar_id: selectedAvatarId },
      voice: { type: 'text', input_text: content, voice_id: selectedVoiceId }
    }],
    dimension: { width: 1280, height: 720 }
  })
});

// 3. Poll for completion
const checkStatus = async (videoId) => {
  const status = await fetch(`/v1/video_status.get?video_id=${videoId}`);
  const data = await status.json();
  
  if (data.data.status === 'completed') {
    return data.data.video_url;
  } else if (data.data.status === 'failed') {
    throw new Error(data.data.error.message);
  }
  
  // Continue polling
  setTimeout(() => checkStatus(videoId), 5000);
};
```

## Use Cases for TrendScout Integration

1. **Automated Video Reports**: Generate daily/weekly trend summaries with avatar presenters
2. **Social Media Content**: Create branded video content for social media campaigns  
3. **Client Presentations**: Automated video reports for clients with professional avatars
4. **Educational Content**: Explain social media trends and insights through video format
5. **Marketing Materials**: Create promotional videos for TrendScout platform features

## Related Endpoints

- **Create Personalized Avatars**: Upload photos to create custom avatars
- **Customize Video Background**: Add custom backgrounds to videos
- **Audio Source as Voice**: Use custom audio files instead of text-to-speech
- **Personal Avatar and Voice**: Use custom trained avatars and voices