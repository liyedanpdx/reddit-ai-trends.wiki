# Reddit AI Trends Wiki

Welcome to the Reddit AI Trends Wiki! This documentation will help you understand, use, and contribute to our Reddit AI trend analysis system.

## 📊 Project Overview

Reddit AI Trends is an automated system that collects, analyzes, and generates comprehensive reports about the latest trends in AI communities on Reddit. The system monitors multiple AI-related subreddits, identifies significant discussions, and produces detailed bilingual (English/Chinese) reports.

## 🔍 Key Features

- **Real-time AI Trend Monitoring**: Track emerging AI technologies and discussions as they happen
- **Multi-community Analysis**: Collect data from various AI-related subreddits to provide a comprehensive view
- **Expert Identification**: Find and highlight contributions from respected community experts
- **Detailed Trend Analysis**: Generate in-depth reports including today's highlights, weekly trend comparisons, and monthly technology evolution
- **Bilingual Support**: Generate reports in both English and Chinese
- **Organized File Structure**: Store reports in year/month/day folders for easy access

## 📚 Documentation Sections

- [Installation and Setup](./installation.md)
- [Configuration Guide](./configuration.md)
- [Report Structure](./report-structure.md)
- [Contributing](./contributing.md)
- [API Reference](./api-reference.md)
- [Frequently Asked Questions](./faq.md)

## 🌟 Core Components

### Data Collection

The system collects data from Reddit using the PRAW API wrapper. It focuses on:

- **Community Posts**: Top and trending posts from AI-related subreddits
- **Discussions**: Comments and conversation threads
- **User Analysis**: Identifying influential contributors and experts

### Analysis & Processing

Content is analyzed through multiple approaches:

- **Topic Classification**: Categorizing posts by AI domains and topics
- **Trend Detection**: Identifying emerging topics and tracking their evolution
- **Expert Recognition**: Using karma, contributions, and awards to recognize domain experts

### Report Generation

Reports are created through an LLM processing pipeline:

- **Data Synthesis**: Summarizing key trends and insights
- **Multilingual Support**: Generating content in multiple languages
- **Rich Formatting**: Creating structured, readable reports with data visualization

## 🔄 Workflow Overview

1. **Data Collection**: System fetches data from configured subreddits
2. **Processing**: Content is analyzed to identify trends and insights
3. **Expert Recognition**: Key contributors are identified
4. **Report Generation**: System creates comprehensive trend reports
5. **Distribution**: Reports are stored in organized file structure and symlinked
6. **Persistence**: Data is stored in MongoDB for historical analysis

## 🤝 How to Contribute

We welcome contributions from the community! See our [Contributing Guide](./contributing.md) for details on:

- Code contributions
- Documentation improvements
- Bug reports
- Feature suggestions

## 📅 Recent Updates

- Added user trophy analysis for better expert identification
- Implemented expertise scoring system
- Enhanced multilingual support
- Improved trend detection algorithms

## 🚀 Future Roadmap

- Personal Data Centers: Implementing personal data centers to facilitate more relevant data searches and customized insights
- Sentiment Analysis: Adding sentiment analysis capabilities to gain deeper understanding of post trends and community reactions
- LLM Fine-tuning: Exploring SFT (Supervised Fine-Tuning) or PPO (Proximal Policy Optimization) approaches to enhance retrieval quality and accuracy

## 📞 Contact

For questions, suggestions, or feedback, please [open an issue](https://github.com/liyedandpx/reddit-ai-trends/issues) on our GitHub repository.

---

*Last updated: March 20, 2025*