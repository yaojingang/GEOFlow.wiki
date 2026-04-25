# Core Capabilities

GEOFlow already covers a fairly complete operating loop.

## 1. Model management

- multi-model integration
- OpenAI-style API compatibility
- model fallback and retry behavior
- smart failover and priority control
- chat and embedding model types
- provider URL adaptation for base URLs and full endpoints

## 2. Material management

- title libraries
- keyword libraries
- image libraries
- author library
- knowledge bases
- knowledge chunks and vectorization status preview
- content prompts and special prompts

## 3. Task scheduling

- task creation
- generation count and publishing cadence settings
- scheduled dispatch
- queue execution
- worker processing
- failure retry
- execution tracking

## 4. Content workflow

- draft generation
- manual review
- auto approval
- publishing-state control
- trash and restore handling

## 5. Frontend delivery

- homepage, category, archive, and article pages
- SEO metadata
- Open Graph
- structured data
- GFM Markdown rendering for headings, lists, tables, and images
- uploaded image path normalization
- theme preview and activation

## 6. Admin operations

- multilingual admin UI
- admin account editing and deletion
- fixed GEOFlow admin brand
- GitHub version update reminders
- first-login welcome letter tied to version rules

## 7. Collaboration and extension

- web admin
- API
- CLI
- Skill ecosystem
- template-package workflow

The real value is not that these modules exist separately, but that they form one system path:

> materials -> tasks -> queue -> generation -> review -> publishing -> frontend -> ongoing maintenance
