# Agent Guidelines for Blog Content

## Draft Creation
When asked to create a new draft, you should also put that into the content
directory and use the `draft: true` front matter. 

Assume we will be creating a page bundles for every post. You will be explicitly
told not to do this when applicable. These should go into `content/post`

When placeholder or sections are mentioned you can create the structure, but don't
make up content to fill them.

Do not include questions to the readers in posts.

When prompted to add an image to a post, you will be provided a file system path.
Do not link directly to that, instead copy the image from that path into the
page bundle, and link it accordingly. Prior to copying any images, if you able
verify the image has no identifiable information including IP addresses/schemes,
names, addresses, phone numbers, etc. Use `exiftool` to strip sensitive information
in the metadata.

Focus on being concise, don't say things for the sake of saying them, make sure
the words we are generating provide value, and are not used simply to fill space.

## Formatting Rules

### Line Length
- Markdown files must have a maximum line width of 120 characters
- Break long paragraphs into multiple lines at natural sentence boundaries
- Preserve readability while maintaining the character limit

### Code Blocks
- Use proper syntax highlighting for code blocks
- Keep code examples concise and focused
- Include comments for complex code snippets

### Lists and Structure
- Use consistent bullet point formatting (- for unordered lists)
- Maintain proper heading hierarchy (##, ###, etc.)
- Add blank lines between sections for readability

## Content Guidelines

### Writing Style
- Write in first person when appropriate for blog posts
- Use conversational tone while maintaining technical accuracy
- Include personal experiences and lessons learned
- End posts with engaging questions for readers

### Technical Content
- Provide practical, actionable information
- Include relevant configuration examples
- Explain the "why" behind technical decisions
- Reference specific tools, versions, and commands when helpful

### Blog Post Structure
- Start with engaging introduction that sets context
- Use `<!--more-->` tag for excerpt breaks
- Include clear section headings
- End with call-to-action or discussion prompt

### Metadata
- Use appropriate categories and tags in front matter
- Set `draft: true` for work-in-progress posts
- Include accurate publication dates
- Use descriptive, SEO-friendly titles

## File Organization

### Naming Conventions
- Use lowercase with hyphens for file names
- Include year in file names for time-sensitive content
- Keep file names descriptive but concise

### Directory Structure
- Place posts in appropriate subdirectories when relevant
- Maintain consistent categorization
- Use logical grouping for related content series

## Proof Reading
If asked to proof read a post, follow these guidelines:
* Assume I am a terrible speller, when in doubt ask me
* Ensure the post uses a consistent perspective (first person, third person, etc)
* Ensure the post uses a consistent time frame (past tense versus current tense)
* Make sure all links are formatted properly.
* Keep an eye out for broken links. Feel free to test links. Many sites might block you
  Consider a 401 or 403 as a working link and just report 404