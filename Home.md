## 🧭 **LLM File Translator Wiki**

Welcome to the **LLM File Translator** Wiki! Here, you'll find all the documentation needed to understand, set up, and contribute to this file translation project using advanced language models.

---

### 📄 **Table of Contents**

1. [Overview](#overview)
2. [Requirements](#requirements)
3. [Installation and Setup](#installation-and-setup)
4. [Usage](#usage)
5. [Technical Details](#technical-details)
6. [Contributions](#contributions)
7. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)

---

### 📝 **Overview**

**LLM File Translator** is a tool designed to translate `.md` and `.pdf` files using a graphical interface built with Tkinter, powered by **LLM Studio** as the translation backend. This project enables multi-language support with a variety of models, providing quick and accurate translations without altering the original file format.

**Key Features:**

- Translation support for `.md` and `.pdf` files.
- Integration with LLM Studio for flexible and accurate translations using multiple models.
- User-friendly GUI with a progress bar to monitor translation status.
- Multi-language support: English, Spanish, French, German, Italian, Portuguese, Chinese, Japanese, Korean, and Russian.

---

### 🔧 **Requirements**

- **Python 3.8+**
- **Dependencies**: Listed in `requirements.txt`.
- **LLM Studio running** with a model loaded and the API server activated.

---

### 🛠️ **Installation and Setup**

#### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/LLM-File-Translator.git
   cd LLM-File-Translator
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

#### LLM Studio Setup

This project uses **LLM Studio** as the translation engine. Follow these steps to set it up:

1. **Load a model in LLM Studio** according to your translation requirements.
2. **Activate the LLM Studio API server** to make it accessible for translation requests.
3. Make sure the `base_url` in `src/main.py` points to the correct API address of LLM Studio.

> **Note**: Currently, this project has been tested with **LLaMA 3** and **LLaMA 2** models in LLM Studio.

---

### ▶️ **Usage**

1. **Run the main script**:

   ```bash
   python src/main.py
   ```

2. **In the GUI**:
   - Select a `.md` or `.pdf` file to translate.
   - Choose the target language from the dropdown menu.
   - Click "Start Translation" to begin. The translated file will be saved automatically in the `translations/` folder.

---

### 💻 **Technical Details**

This project is organized into three main files in the `src/` folder:

- **main.py**: Manages the graphical interface, connects the input file with translation modules, and displays progress.
- **translate.py**: Contains translation functions, handling requests to LLM Studio and processing responses.
- **utils.py**: Includes helper functions for reading files and splitting text into manageable translation blocks.

#### Project Structure

```plaintext
/project-root
├── src/
│   ├── main.py               # GUI code
│   ├── translate.py          # Translation functions
│   └── utils.py              # Helper functions
├── docs/                     # Documentation
├── tests/                    # Automated tests
├── translations/             # Translated file outputs
├── README.md                 # Project overview
└── requirements.txt          # Python dependencies
```

---

### 👥 **Contributions**

To contribute to the project:

1. **Fork** the repository.
2. **Create** a new branch:
   ```bash
   git checkout -b feature/your-feature
   ```
3. **Commit** your changes:
   ```bash
   git commit -m "Add new feature"
   ```
4. **Push** to your branch:
   ```bash
   git push origin feature/your-feature
   ```
5. **Open** a Pull Request on GitHub.

---

### ❓ **Frequently Asked Questions (FAQ)**

#### What should I do if the translation fails?

Ensure that LLM Studio is running with a model loaded and the API server activated. Also, verify that `base_url` in `main.py` is correctly set.

#### Can I use models other than LLaMA?

Yes, LLM Studio allows flexibility in models. You can configure any compatible model for translation.

#### Where are the translated files saved?

Translated files are automatically saved in the `translations/` folder in the project's root directory.

#### What operating systems are supported?

This project should be compatible with any operating system that supports Python and Tkinter, including Windows, macOS, and Linux.

---

For more information or questions, refer to the [Official LLM Studio Documentation](https://llmstudio.com/docs) or contact the developer at [your-email@example.com].
