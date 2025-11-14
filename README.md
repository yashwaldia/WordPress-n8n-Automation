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
Schedule Trigger (Every 10 min)
↓
Get Many Posts (WordPress)
↓
Message a Model (Gemini AI)
↓
Code in JavaScript (Parse & Structure)
↓
Update a Post (WordPress)

### Node Details

1. **Schedule Trigger**: Initiates workflow execution at regular intervals
2. **Get Many Posts**: Fetches recently published WordPress posts
3. **Message a Model**: Sends post content to Gemini API for SEO enhancement
4. **Code in JavaScript**: Parses AI response and structures data for WordPress
5. **Update a Post**: Updates the original post with enhanced content

## 📊 Generated Content Structure

The automation creates the following content sections:

- **Badge HTML**: Eye-catching badge for post categorization
- **SEO Title**: Optimized title for search engines
- **SEO Description**: Meta description for better SERP visibility
- **Market Introduction**: Contextual introduction to the topic
- **Data Matrix**: Structured data presentation (when applicable)
- **Enriched Analysis**: In-depth analysis with enhanced formatting
- **Finance Tags**: Auto-generated tags for better content discovery
- **Focus Keyword**: Primary SEO keyword extraction

## 🎨 Custom Styling

The workflow includes inline CSS styling for consistent formatting:
- Uppercase section headers with blue bottom borders
- Responsive typography
- Hidden tag embedding for SEO purposes
- Badge styling for visual hierarchy

## ⚙️ Configuration Options

### Modify Post Query Parameters

Edit the "Get many posts" node to adjust:
{
"order": "desc",
"orderBy": "date",
"status": "publish",
"per_page": 10 // Add this to limit posts per execution
}

### Customize AI Prompt

Update the Gemini prompt in the "Message a model" node to generate different content styles or structures based on your requirements.

## 🐛 Troubleshooting

### Common Issues

**Issue**: Workflow fails with authentication error
- **Solution**: Verify WordPress API credentials and ensure REST API is enabled

**Issue**: Gemini API returns errors
- **Solution**: Check API key validity and quota limits in Google AI Studio

**Issue**: Posts not updating
- **Solution**: Ensure the author ID in the "Update a post" node matches your WordPress user ID

## 📝 Usage

Once configured and activated:

1. The workflow runs automatically based on the schedule
2. New published posts are fetched from WordPress
3. Each post is sent to Gemini AI for SEO enhancement
4. AI-generated content is parsed and structured
5. Original posts are updated with enhanced SEO content
6. Monitor execution in n8n's execution history

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this workflow:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request


**Note**: Remember to never commit your actual API keys or credentials to the repository. Use environment variables or n8n's credential management system.
