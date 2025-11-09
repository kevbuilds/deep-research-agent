# 🔬 Deep Research Agent

An intelligent AI-powered research assistant that automatically performs comprehensive web research and delivers detailed reports via email.

## ✨ Features

- **🤖 Multi-Agent System**: Coordinates multiple specialized agents for planning, searching, writing, and emailing
- **🔍 Automated Web Search**: Intelligently plans and executes multiple web searches based on your query
- **📝 Comprehensive Reports**: Generates detailed 5-10 page reports with proper structure and citations
- **📧 Email Delivery**: Automatically formats and sends HTML reports via email
- **🎨 Interactive UI**: User-friendly Gradio interface for easy interaction
- **📊 Real-time Progress**: Live status updates as research progresses

## 🏗️ Architecture

The system uses the OpenAI Agents SDK to orchestrate four specialized agents:

1. **Planner Agent** - Analyzes your query and creates a strategic search plan
2. **Search Agent** - Executes web searches and summarizes findings
3. **Writer Agent** - Synthesizes research into a comprehensive report
4. **Email Agent** - Formats and delivers the final report

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- OpenAI API key
- SendGrid API key (for email delivery)

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd deep_research
```

2. Install dependencies:
```bash
pip install gradio python-dotenv openai-agents sendgrid
```

3. Set up environment variables:

Create a `.env` file in the project directory:
```env
OPENAI_API_KEY=your_openai_api_key_here
SENDGRID_API_KEY=your_sendgrid_api_key_here
SENDER_EMAIL=your_verified_sender@example.com
RECIPIENT_EMAIL=recipient@example.com
```

### Running the Application

```bash
python deep_research.py
```

The Gradio interface will automatically open in your browser at `http://127.0.0.1:7860`

## 📖 Usage

1. **Enter Your Research Query**: Type any topic you want to research (e.g., "Impact of AI on healthcare")
2. **Click Run**: The system will automatically:
   - Plan optimal search queries
   - Execute web searches
   - Compile findings into a report
   - Send the report to your email
3. **View Progress**: Watch real-time updates as the research progresses
4. **Receive Report**: Get a comprehensive markdown report in your email

## 🎯 Example Queries

- "Latest developments in quantum computing"
- "Climate change impact on agriculture"
- "Trends in renewable energy 2025"
- "Ethics of artificial intelligence"
- "Impact of remote work on productivity"

## 📁 Project Structure

```
deep_research/
├── deep_research.py       # Main Gradio application
├── research_manager.py    # Orchestrates the research workflow
├── planner_agent.py       # Plans search strategies
├── search_agent.py        # Executes web searches
├── writer_agent.py        # Generates comprehensive reports
├── email_agent.py         # Handles email delivery
└── README.md             # This file
```

## 🔧 Configuration

### Search Settings

Modify `planner_agent.py` to adjust the number of searches:
```python
HOW_MANY_SEARCHES = 5  # Default is 5
```

### Report Length

Adjust report parameters in `writer_agent.py`:
```python
INSTRUCTIONS = (
    # ...
    "Aim for 5-10 pages of content, at least 1000 words."
)
```

### Email Settings

Email configuration is handled via environment variables:
- `SENDER_EMAIL`: Your verified SendGrid sender email
- `RECIPIENT_EMAIL`: Where to send reports
- `SENDGRID_API_KEY`: Your SendGrid API key

## 🛠️ How It Works

1. **Query Analysis**: The Planner Agent analyzes your research question and generates 5 targeted search queries
2. **Parallel Searching**: Search queries are executed concurrently for efficiency
3. **Content Synthesis**: The Writer Agent combines all findings into a structured report
4. **Email Delivery**: The report is formatted as HTML and delivered via SendGrid

## 🔍 Tracing & Debugging

The system uses OpenAI's tracing feature. Each research session provides a trace URL:
```
View trace: https://platform.openai.com/traces/trace?trace_id=...
```

Visit this URL to see detailed execution logs and debug any issues.

## 📋 Requirements

- `gradio>=5.0`
- `python-dotenv>=1.0`
- `openai-agents>=0.5.0`
- `sendgrid>=6.0`

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

Built with:
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)
- [Gradio](https://gradio.app/)
- [SendGrid](https://sendgrid.com/)

## 💡 Tips

- **Be Specific**: More specific queries yield better results
- **Check Spam**: First-time emails may land in spam folder
- **API Costs**: Each research session uses multiple API calls; monitor your OpenAI usage
- **Email Limits**: SendGrid free tier has sending limits; upgrade if needed

## 🐛 Troubleshooting

### Email Not Received
- Check spam folder
- Verify `SENDER_EMAIL` is verified in SendGrid
- Check SendGrid dashboard for delivery status
- Ensure `SENDGRID_API_KEY` is correct

### SSL Certificate Errors
```bash
pip install --upgrade certifi
```

### Import Errors
Ensure all dependencies are installed:
```bash
pip install -r requirements.txt
```

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Happy Researching! 🚀**
