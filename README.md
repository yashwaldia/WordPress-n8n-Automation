# WordPress-n8n-Automation

An n8n workflow automation that enhances WordPress blog posts with AI-generated SEO content using Google's Gemini API. This automation fetches published posts, generates optimized content, and updates posts automatically on a scheduled basis.

## 🚀 Features

- **Automated SEO Enhancement**: Automatically improves SEO for WordPress posts without manual intervention
- **AI-Powered Content Generation**: Leverages Google Gemini 2.5 Flash Lite to generate SEO-optimized titles, meta descriptions, and analysis
- **Scheduled Execution**: Runs every 10 minutes to process new posts
- **Custom Content Structure**: Generates badges, market introductions, data matrices, and in-depth analysis sections
- **Tag Management**: Automatically extracts and embeds finance-related tags for better categorization

## 📋 Prerequisites

Before setting up this automation, ensure you have:

- An active n8n instance (self-hosted or cloud)
- WordPress website with REST API enabled
- WordPress API credentials (username/application password)
- Google Gemini API key
- Basic understanding of n8n workflows

## 🛠️ Tech Stack

- **n8n**: Workflow automation platform
- **WordPress REST API**: For fetching and updating posts
- **Google Gemini API**: AI model for content generation
- **JavaScript**: Custom parsing and data transformation

## 📦 Installation

### Step 1: Import the Workflow

1. Download the `WordPress-SEO-Enhancement-with-Gemini-3.json` file from this repository
2. Open your n8n instance
3. Navigate to **Workflows** → **Import from File**
4. Select the downloaded JSON file
5. Click **Import**

### Step 2: Configure Credentials

#### WordPress API Credentials

1. In n8n, go to **Credentials** → **New**
2. Select **WordPress API**
3. Enter your WordPress site details:
   - **URL**: Your WordPress site URL (e.g., `https://yoursite.com`)
   - **Username**: Your WordPress username
   - **Password**: Application password (generated from WordPress user profile)

#### Google Gemini API Credentials

1. Go to **Credentials** → **New**
2. Select **Google PaLM API**
3. Enter your **API Key** from Google AI Studio

### Step 3: Customize Workflow Settings

#### Schedule Trigger Node
- **Default**: Runs every 10 minutes
- **To Modify**: Open the "Schedule Trigger" node and adjust the interval as needed

#### Get Many Posts Node
Configure post retrieval parameters:
- **Order**: `desc` (newest first)
- **Order By**: `date`
- **Status**: `publish`

#### Message a Model Node
The Gemini prompt is pre-configured but can be customized to match your content style and SEO requirements.

## 🔄 Workflow Structure

