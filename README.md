# AI-Web-Scraper
 
## What this is
 
This repository is a small Streamlit application that turns web pages into text and uses a locally hosted Ollama model to extract requested information.
 
The workflow is:
 
1. The user enters a URL.
2. Selenium connects through a Bright Data Scraping Browser.
3. Selenium retrieves the rendered HTML, waits for CAPTCHA solving, and returns the page source.
4. BeautifulSoup removes scripts, styles, and markup noise.
5. The cleaned text is split into chunks.
6. A local Llama 3 model extracts text that matches the user's natural-language description.
 
It is a demonstration project for combining browser automation, web parsing, LangChain, and local LLM inference.
 
## Repository information
 
- **Repository:** `techwithtim/AI-Web-Scraper`
- **URL:** https://github.com/techwithtim/AI-Web-Scraper
- **Repository ID:** `845870791`
- **Description:** "An AI web scraper using ollama, brightdata, selenium and other libraries."
- **Primary language:** Python — 100%
- **Default branch:** `main`
- **Visibility:** Public
- **License:** No license declared
- **Stars:** 427
- **Forks:** 210
- **Open issues:** 9
- **Created:** August 22, 2024
- **Last pushed:** October 17, 2024
 
## Stack
 
- **Language:** Python
- **UI framework:** Streamlit
- **Browser automation:** Selenium with Bright Data / Chromium Remote Connection
- **HTML parsing:** BeautifulSoup
- **LLM framework:** LangChain
- **Local model runtime:** Ollama
- **Model:** `llama3`
- **Environment configuration:** `python-dotenv`
 
## Notable dependencies
 
- `streamlit`
- `langchain`
- `langchain_ollama`
- `selenium`
- `beautifulsoup4`
- `lxml`
- `html5lib`
- `python-dotenv`
 
Versions are not pinned in `requirements.txt`.
 
## Repository structure
 
```text
main.py          Streamlit interface and application orchestration
scrape.py        Selenium scraping, HTML extraction, cleanup, and chunking
parse.py         Ollama/LangChain prompt and extraction logic
requirements.txt Python dependencies
sample.env       Example Bright Data WebDriver URL variable
chromedriver     Bundled Chromium driver binary
README.md        Minimal project description
```
 
## Runtime flow
 
### `main.py`
 
`main.py` is the Streamlit entry point.
 
It displays:
 
- A URL text field
- A "Scrape Website" button
- A DOM-content expander
- A parsing-description field
- A "Parse Content" button
 
After scraping, the application stores cleaned text in:
 
```python
st.session_state.dom_content
```
 
This is why the parsing interface only appears after a page has been scraped.
 
The parsing flow is:
 
```python
dom_chunks = split_dom_content(
    st.session_state.dom_content
)
 
parsed_result = parse_with_ollama(
    dom_chunks,
    parse_description
)
```
 
### `scrape.py`
 
This module has four responsibilities.
 
#### 1. Browser connection
 
`scrape_website()` reads `SBR_WEBDRIVER` from the environment:
 
```python
SBR_WEBDRIVER = os.getenv("SBR_WEBDRIVER")
```
 
It creates a Selenium remote connection through:
 
```python
ChromiumRemoteConnection(
    SBR_WEBDRIVER,
    "goog",
    "chrome"
)
```
 
The first argument is a Bright Data Scraping Browser WebDriver endpoint.
 
#### 2. Page rendering
 
The browser navigates to the supplied URL:
 
```python
driver.get(website)
```
 
It waits for Bright Data's CAPTCHA-solving command:
 
```python
driver.execute(
    "executeCdpCommand",
    {
        "cmd": "Captcha.waitForSolve",
        "params": {"detectTimeout": 10000},
    },
)
```
 
This indicates that JavaScript rendering and CAPTCHA handling are delegated to the remote browser service.
 
Finally, the application retrieves:
 
```python
html = driver.page_source
```
 
This preserves the rendered page DOM as HTML.
 
#### 3. Body extraction
 
`extract_body_content()` uses BeautifulSoup to locate the body:
 
```python
body_content = soup.body
```
 
It returns an empty string if no body element exists.
 
HTML outside the `<body>` element, such as `<head>` metadata, is discarded.
 
#### 4. Text cleanup
 
`clean_body_content()` removes:
 
- `<script>` elements
- `<style>` elements
 
It then converts the remaining HTML into newline-separated text:
 
```python
cleaned_content = soup.get_text(separator="\n")
```
 
Blank lines and surrounding whitespace are removed.
 
#### 5. Chunking
 
`split_dom_content()` divides cleaned text into 6,000-character chunks:
 
```python
dom_content[i:i + 6000]
```
 
Chunking helps because:
 
- LLM context windows are limited.
- LangChain sends each chunk to Ollama separately.
- Parsing smaller batches is more reliable than sending an entire page at once.
 
### `parse.py`
 
`parse.py` initializes Ollama through LangChain:
 
```python
model = OllamaLLM(model="llama3")
```
 
This requires Ollama to already be running locally and a model named `llama3` to have been downloaded.
 
The prompt instructs the model to:
 
- Extract only requested information.
- Avoid commentary or explanations.
- Return an empty string if no match exists.
- Return only explicitly matching data.
 
For every DOM chunk, it invokes the LangChain prompt:
 
```python
chain.invoke({
    "dom_content": chunk,
    "parse_description": parse_description,
})
```
 
All chunk responses are appended and joined with newline characters.
 
Example parsing instructions include:
 
- "Return all product names and prices."
- "Extract every email address."
- "List all article headings."
- "Find the company's address."
 
## How to run it
 
### 1. Install Ollama
 
Install Ollama and download the required model:
 
```bash
ollama pull llama3
```
 
Keep Ollama running in the background.
 
### 2. Clone the repository
 
```bash
git clone https://github.com/techwithtim/AI-Web-Scraper.git
cd AI-Web-Scraper
```
 
### 3. Install Python dependencies
 
```bash
pip install -r requirements.txt
```
 
### 4. Configure Bright Data
 
Copy `sample.env` to `.env`:
 
```bash
cp sample.env .env
```
 
Set the Bright Data Selenium WebDriver URL:
 
```dotenv
SBR_WEBDRIVER="your-bright-data-scraping-browser-webdriver-url"
```
 
Bright Data credentials or connection information are required external dependencies.
 
### 5. Start Streamlit
 
```bash
streamlit run main.py
```
 
Open the local URL printed by Streamlit.
 
## Application behavior
 
1. The user enters a webpage URL.
2. Streamlit calls `scrape_website()`.
3. Selenium connects to the Bright Data remote Chrome service.
4. Selenium navigates to the page.
5. Bright Data waits for CAPTCHA completion.
6. Selenium retrieves the complete rendered HTML.
7. BeautifulSoup extracts the body.
8. Scripts and styles are removed.
9. The text is cleaned and split into 6,000-character chunks.
10. The user enters the requested parsing description.
11. Every chunk is submitted to the local Llama 3 model.
12. Streamlit displays the combined extracted output.
 
## Strengths
 
- Clear separation between scraping and parsing.
- Uses rendered pages instead of only raw HTTP responses.
- Handles bot checks through Bright Data.
- Uses a local LLM, avoiding a hosted Ollama API key.
- Chunking limits individual requests to manageable text sizes.
- The Streamlit interface is easy to understand and modify.
 
## Weaknesses
 
- Bright Data is a paid, externally hosted dependency.
- Ollama must be installed and running separately.
- The app assumes the `llama3` model is available.
- CAPTCHA failure handling is limited to printing status.
- Per-chunk results are concatenated without deduplication or structured aggregation.
- Scraping and parsing errors are not converted into friendly Streamlit errors.
- BeautifulSoup removes source HTML structure and does not retain reliable selectors or link metadata.
- Invalid or unreachable URLs are not validated.
- The app scrapes only one page per operation.
- It does not automatically crawl or follow links.
- It has no authentication or persistent session management.
- Scraped text is stored only in Streamlit session state.
- It has no test suite or CI workflow.
- Dependency versions are not pinned.
- The repository has no license.
- The bundled `chromedriver` is not used by the current Selenium implementation.
- The README contains only a short description and promotional content, not setup instructions.
 
## Try asking
 
- "How does `parse_with_ollama()` combine the results from all 6,000-character chunks?"
- "Can `scrape.py` use a normal local Selenium browser instead of Bright Data?"
- "What happens if CAPTCHA solving fails or `SBR_WEBDRIVER` is missing?"
 