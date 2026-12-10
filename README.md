# ChangeLens AI

### Intelligent Code Change Impact Analyzer

**Understand the impact before changing the code.**

ChangeLens AI is a web-based software analysis application designed to help Java developers identify the potential impact of source code changes. It combines static code analysis, dependency graph visualization, change impact analysis, structural risk assessment, and AI-powered explanations.

## 1. Project Information

| Information | Details |
|---|---|
| Project Name | ChangeLens AI |
| Course | Software Design I |
| University | Purdue University Northwest |
| Academic Semester | Fall 2026 |
| Team Members | Hemanth Gangavarapu and Puja Battina |
| Application Type | Full-Stack Web Application |

## 2. Problem Statement

Modern software applications contain multiple interconnected classes and components. A modification to one class can potentially affect several other classes that depend on it, directly or indirectly.

Manually identifying these dependencies can be time-consuming, particularly in large software projects.

ChangeLens AI addresses this problem by analyzing Java source code, identifying supported class-level dependencies, visualizing relationships, and providing potential change impact reports before developers modify their code.

The application helps developers:

- Understand software dependencies.
- Identify potentially affected classes.
- Reduce manual code investigation.
- Prioritize code reviews and regression testing.
- Make more informed software maintenance decisions.

## 3. Main Features

### 3.1 Code Analysis

- Analyze individual Java source code snippets.
- Extract package declarations.
- Identify imports.
- Identify classes and interfaces.
- Extract method names.
- Display structured analysis results.
- Handle invalid Java syntax.

### 3.2 Java Project Upload

- Upload individual Java source files.
- Select multiple Java files.
- Select an entire project folder.
- Include Java files from nested directories.
- Prevent duplicate file selections.
- Filter unsupported file types.
- Remove individual files or clear the selection.
- Display project analysis statistics.

### 3.3 Dependency Analysis

- Identify supported class-level dependencies.
- Extract structural relationships using static analysis.
- Represent relationships using fully qualified class names.
- Identify connections between analyzed Java classes.

### 3.4 Interactive Dependency Graph

- Visualize Java classes as graph nodes.
- Represent dependencies as directed edges.
- Select individual classes.
- Inspect class information and dependencies.
- Zoom and pan across the dependency graph.

### 3.5 Change Impact Analysis

- Select a Java class for impact analysis.
- Identify direct dependencies affected by a potential change.
- Identify indirect or transitive dependents.
- Display potential impact paths.
- Report dependency depth.
- Calculate the total number of potentially affected classes.

### 3.6 Automatic Impact Analysis

- Provide automated structural impact analysis.
- Help developers identify potentially significant areas of the project.
- Support investigation of classes with substantial dependency relationships.

### 3.7 Structural Risk Assessment

- Display structural risk scores.
- Categorize potential change impact.
- Report project reach.
- Help developers prioritize review and testing.

Risk scores are heuristic indicators of structural impact, not statistical probabilities of software failure.

### 3.8 AI-Powered Explanations

- Generate natural-language explanations of impact analysis results.
- Explain potential consequences of code changes.
- Suggest areas for regression testing.
- Use a locally hosted language model through Ollama.

### 3.9 AI Chat

- Ask questions about analyzed Java projects.
- Explore class and method information.
- Understand dependency relationships.
- Obtain explanations of potential change impacts.

AI-generated responses are advisory and may require developer verification.

## 4. Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React | User interface development |
| TypeScript | Type-safe frontend development |
| Vite | Development server and production build |
| CSS | Application styling |

### Backend

| Technology | Purpose |
|---|---|
| Java 21 | Backend programming language |
| Spring Boot | Backend application framework |
| JavaParser | Java source code parsing |
| REST APIs | Frontend-backend communication |
| Maven | Dependency management, builds and testing |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| Ollama | Local language model execution |
| Qwen2.5-Coder 3B | Code-related explanations |
| Prompt Engineering | Providing analysis context to the model |

### Development and Testing

- Git
- GitHub
- GitHub Spec Kit
- JUnit
- Maven Surefire
- Visual Studio Code

## 5. System Architecture

ChangeLens AI follows a modular client-server architecture that separates the user interface, backend analysis engine, and AI integration.

```mermaid
flowchart TD
    A[User] --> B[React and TypeScript Frontend]
    B -->|HTTP REST Requests| C[Spring Boot Backend]
    C --> D[JavaParser]
    D --> E[Abstract Syntax Tree]
    E --> F[Dependency Analysis Engine]
    F --> G[Directed Dependency Graph]
    G --> H[Change Impact Analysis]
    H --> I[Structural Risk Assessment]
    I --> J[Analysis Results]
    J --> B
    J --> K[AI Integration Service]
    K --> L[Ollama]
    L --> M[Qwen2.5-Coder 3B]
    M --> K
    K --> B
```

The core analysis engine operates independently of the AI explanation layer.

Static analysis identifies structural relationships, while AI helps explain the computed results in natural language.

## 6. How the Application Works

1. The user enters Java source code or uploads Java project files.
2. The frontend validates the selected input.
3. The frontend sends the source code to the Spring Boot backend.
4. JavaParser parses the source code into Abstract Syntax Trees (ASTs).
5. The analysis engine extracts structural information and supported dependencies.
6. Classes and relationships are represented as a directed dependency graph.
7. The user selects a class for impact analysis.
8. Reverse dependency traversal identifies potential direct and indirect impacts.
9. Structural risk information is calculated and displayed.
10. The user can optionally request AI-generated explanations or ask questions through AI Chat.

## 7. Dependency and Impact Analysis Example

Consider the following Java classes:

- PaymentService
- OrderService
- RefundService
- CheckoutController
- NotificationService

```mermaid
flowchart TD
    A[CheckoutController] --> B[OrderService]
    B --> C[PaymentService]
    D[RefundService] --> C
    E[NotificationService]
```

If PaymentService is modified:

| Impact Type | Classes |
|---|---|
| Selected Class | PaymentService |
| Direct Impact | OrderService, RefundService |
| Indirect Impact | CheckoutController |
| Not Reached | NotificationService |

The application follows reverse dependency relationships to identify potentially affected classes.

The results indicate potential structural impact rather than guaranteed software defects.

## 8. Prerequisites

Install the following software before running the application:

| Software | Requirement |
|---|---|
| Java Development Kit | Java 21 |
| Apache Maven | Maven 3.9+ recommended |
| Node.js | Node.js 22.12+ recommended |
| npm | Compatible with the installed Node.js version |
| Git | Required for cloning the repository |
| Ollama | Required for local AI features |
| Web Browser | Chrome, Safari, Firefox, or Edge |

Download links:

- Java: https://adoptium.net/
- Maven: https://maven.apache.org/download.cgi
- Node.js: https://nodejs.org/
- Git: https://git-scm.com/
- Ollama: https://ollama.com/download

Verify the installations:

```bash
java -version
mvn -version
node -v
npm -v
git --version
ollama --version
```

## 9. Installation and Setup

### Step 1: Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/Hemanth0103/ChangeLens-AI.git
```

Navigate to the project directory:

```bash
cd ChangeLens-AI
```

### Step 2: Install Backend Dependencies

```bash
cd backend
mvn clean install
```

Maven downloads the required backend dependencies and builds the application.

### Step 3: Install Frontend Dependencies

From the project root:

```bash
cd frontend
npm install
```

### Step 4: Download the AI Model

Install Ollama and execute:

```bash
ollama pull qwen2.5-coder:3b
```

Verify the model installation:

```bash
ollama list
```

The model should appear in the installed model list.

An internet connection is required for the initial dependency and model downloads.

## 10. Running the Application

Open three separate terminal windows or tabs.

### Terminal 1: Start the Backend

From the project root:

```bash
cd backend
mvn spring-boot:run
```

Backend URL:

http://localhost:8080

### Terminal 2: Start the Frontend

From the project root:

```bash
cd frontend
npm run dev
```

Frontend URL:

http://localhost:5173

### Terminal 3: Start Ollama

```bash
ollama serve
```

Ollama API URL:

http://localhost:11434

If Ollama reports that the address is already in use, an Ollama instance may already be running.

Verify the installed model:

```bash
ollama list
```

### Step 4: Open the Application

Open the following URL in a web browser:

http://localhost:5173

Keep the required services running while using the application.

## 11. Application Services

| Service | Default Port | Purpose |
|---|---|---|
| React Frontend | 5173 | User interface |
| Spring Boot Backend | 8080 | REST APIs and analysis engine |
| Ollama | 11434 | Local AI model execution |

If Vite selects a different available port, use the URL displayed in its terminal output.

## 12. User Guide

### Code Analysis

1. Open the Code Analysis module.
2. Paste Java source code into the editor.
3. Click Analyze Java Code.
4. Review the package, imports, classes, interfaces, and methods.

### Project Upload

1. Open the Project Upload module.
2. Select Choose Java Files or Choose Project Folder.
3. Select the required Java source files.
4. Review the selected file list.
5. Click Analyze Project.
6. Review the project analysis results.

### Dependency Graph

1. Analyze a Java project.
2. Open the Dependency Graph module.
3. Explore the relationships between classes.
4. Select individual nodes to inspect class information.
5. Use zoom and pan controls to navigate the graph.

### Change Impact Analysis

1. Select an analyzed Java class.
2. Run impact analysis.
3. Review direct and indirect impacts.
4. Examine dependency paths and structural risk information.
5. Optionally generate an AI-powered explanation.

### AI Chat

1. Analyze a Java project.
2. Open the AI Chat interface.
3. Enter a question about the analyzed project.
4. Review the generated response.
5. Verify important claims against the structural analysis results.

## 13. Sample Java Code

The following example can be used to test the Code Analysis module:

```java
package com.example;

import java.util.List;
import java.util.ArrayList;

public class Student {

    private String name;
    private int age;

    public void study() {
        System.out.println("Student is studying");
    }

    public void attendClass() {
        System.out.println("Attending class");
    }

    public String getName() {
        return name;
    }
}
```

Expected results:

| Property | Expected Result |
|---|---|
| Package | com.example |
| Imports | 2 |
| Classes | 1 |
| Class Name | Student |
| Methods | 3 |
| Method Names | study, attendClass, getName |

## 14. Real-World Sample Project

ChangeLens AI was tested using the open-source Spring PetClinic application.

Repository:

https://github.com/spring-projects/spring-petclinic

To obtain the sample project:

```bash
git clone https://github.com/spring-projects/spring-petclinic.git
```

Select the Java source directory:

```text
spring-petclinic/src/main/java
```

Upload this folder using the Choose Project Folder option.

The following results were recorded during development testing:

| Metric | Observed Result |
|---|---:|
| Java Files Analyzed | 30 |
| Classes Identified | 25 |
| Dependencies Identified | 40 |

The exact results may differ if a different version of Spring PetClinic is downloaded.

### BaseEntity Impact Analysis

| Metric | Observed Result |
|---|---:|
| Selected Class | BaseEntity |
| Direct Impact | 4 |
| Indirect Impact | 16 |
| Total Impacted Classes | 20 |
| Maximum Dependency Depth | 3 |
| Project Reach | 83.33% |
| Structural Risk Score | 90/100 |
| Risk Classification | HIGH |

These are recorded application outputs from the tested project version, not independently established ground-truth measurements.

## 15. REST API Overview

| Endpoint | Purpose |
|---|---|
| /api/analyze/java | Individual Java code analysis |
| /api/projects/analyze | Java project upload and analysis |
| /api/analyze/graph | Dependency graph generation |
| /api/analyze/impact | Change impact analysis |
| /api/analyze/automatic-impact | Automatic impact analysis |
| /api/ai/explain | AI-generated explanations |
| /api/ai/impact-explanation | AI-powered impact explanations |
| /api/ai/chat | Project-related AI chat |

### Example API Request

Test the Java Code Analysis endpoint:

```bash
curl -X POST http://localhost:8080/api/analyze/java \
  -H "Content-Type: text/plain" \
  --data-binary 'public class Student {
      public void study() {}
  }'
```

The backend returns structured JSON containing information about the analyzed Java code.

## 16. Project Structure

The following is a simplified representation of the repository:

```text
ChangeLens-AI/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   │   └── components/
│   ├── public/
│   └── package.json
│
├── .specify/
├── .agents/
└── README.md
```

## 17. Testing

The application was evaluated using automated backend testing, manual functional testing, integration testing, edge-case testing, and real-world project validation.

### Automated Backend Tests

Navigate to the backend directory:

```bash
cd backend
mvn test
```

Previously verified automated test results:

| Metric | Result |
|---|---:|
| Tests Executed | 86 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Build Status | SUCCESS |

The current test count can be verified by running the Maven test command.

### Manual Functional Testing

| Test Scenario | Observed Result |
|---|---|
| Valid Java source code | Passed |
| Package and import extraction | Passed |
| Class and method extraction | Passed |
| Multiple Java file selection | Passed |
| Project folder selection | Passed |
| Duplicate file prevention | Passed |
| Unsupported file handling | Passed |
| Invalid Java syntax handling | Passed |
| Dependency graph visualization | Passed |
| Class selection | Passed |
| Change impact analysis | Passed |
| Structural risk display | Passed |
| Backend unavailable error handling | Passed |
| Local Ollama model execution | Passed |
| AI-generated explanations | Functional with accuracy limitations |
| Method-name rendering after fix | Passed |

### Frontend Production Build

```bash
cd frontend
npm run build
```

The frontend production build completed successfully during final development verification.

A JavaScript bundle-size warning was reported. This is a performance optimization warning and did not prevent the production build from completing.

## 18. Software Design Principles

The project applies the following software design principles:

### Modularity

The application is divided into separate components for source code analysis, project upload, dependency visualization, impact analysis, and AI integration.

### Separation of Concerns

Frontend presentation, backend processing, analysis logic, and AI communication are assigned separate responsibilities.

### Loose Coupling

The frontend and backend communicate through REST APIs, reducing direct dependencies between their implementation details.

### High Cohesion

Related functionality is organized into focused components and services.

### Maintainability

The modular architecture supports debugging, testing, and future feature development.

### Specification-Driven Development

GitHub Spec Kit was incorporated into the repository to support structured project specifications and development planning.

## 19. User Interface

The application provides a browser-based interface containing:

| Module | Description |
|---|---|
| Code Analysis | Analyze individual Java source code snippets |
| Project Upload | Select and analyze multiple Java source files |
| Dependency Graph | Explore interactive class relationships |
| Impact Analysis | Review potential direct and indirect impacts |
| Automatic Impact Analysis | Explore automated structural impact results |
| AI Explanation | Generate natural-language impact explanations |
| AI Chat | Ask questions about analyzed source code |

The application uses interactive controls, structured result panels, dependency visualizations, and error messages to help users navigate the analysis workflow.

No sample user account or authentication credentials are required for the local analysis workflow.

## 20. Troubleshooting

### Backend Port Already in Use

Ensure another application is not using port 8080.

On macOS or Linux:

```bash
lsof -i :8080
```

Identify the process before deciding whether to stop it.

### Frontend Not Loading

Ensure the frontend development server is running:

```bash
npm run dev
```

Open the URL displayed in the terminal.

### AI Model Not Available

Verify the model installation:

```bash
ollama list
```

If the required model is missing:

```bash
ollama pull qwen2.5-coder:3b
```

### Ollama Address Already in Use

Ollama may already be running.

Verify model execution:

```bash
ollama run qwen2.5-coder:3b "Explain Java in one sentence."
```

### Java Files Cannot Be Parsed

Ensure the uploaded files:

- Have a .java extension.
- Contain valid Java source code.
- Are readable by the application.

### Uploaded Files Are Too Large

The backend may enforce multipart upload limits.

Try selecting a smaller collection of Java files.

The maximum supported project size has not been formally benchmarked.

### AI Responses Contain Incorrect Information

AI-generated explanations may contain unsupported claims.

Use the dependency graph and structural analysis results as the primary source of information.

## 21. Current Limitations

- The application currently focuses on Java source code.
- Static analysis may not capture every runtime dependency.
- Reflection and dynamic behavior may not be fully represented.
- Structural risk scores are heuristic indicators.
- The application does not guarantee bug prediction.
- AI-generated explanations may contain inaccuracies.
- Maximum project size and scalability have not been formally benchmarked.
- Docker-based deployment is not part of the current tested setup.
- The application recommends review and testing areas but does not automatically execute regression tests for uploaded projects.

## 22. Future Improvements

- Support additional programming languages.
- Improve method-level dependency analysis.
- Enhance Java symbol resolution.
- Improve AI grounding and response accuracy.
- Support larger Java projects.
- Introduce Docker-based deployment.
- Integrate GitHub pull-request analysis.
- Add automated regression test recommendations.
- Improve frontend bundle optimization.
- Expand automated and performance testing.
- Introduce downloadable impact analysis reports.

## 23. Team Contributions

### Hemanth Gangavarapu — Backend Development

- Java and Spring Boot development.
- REST API implementation.
- JavaParser integration.
- Dependency analysis.
- Change impact analysis.
- AI integration.
- Backend testing and validation.
- Repository integration.

### Puja Battina — Frontend Development

- React and TypeScript development.
- User interface design.
- Project upload interface.
- Dependency graph visualization.
- Impact analysis interface.
- AI interaction interface.
- Frontend functional testing.

### Collaborative Contributions

- Project requirements and planning.
- Software architecture and design.
- Frontend-backend integration.
- Functional testing.
- Documentation.
- Project demonstration.

## 24. AI-Assisted Development Disclosure

AI-assisted development tools were used during project planning, implementation, debugging, testing assistance, and documentation.

The project team is responsible for reviewing, understanding, validating, and maintaining the submitted implementation.

The application's AI-generated explanations are supporting features and should not be treated as guaranteed factual analysis.

## 25. References and Acknowledgments

The project uses and acknowledges the following technologies and resources:

- Java: https://www.oracle.com/java/
- Spring Boot: https://spring.io/projects/spring-boot
- JavaParser: https://javaparser.org/
- React: https://react.dev/
- TypeScript: https://www.typescriptlang.org/
- Vite: https://vite.dev/
- Apache Maven: https://maven.apache.org/
- JUnit: https://junit.org/
- Ollama: https://ollama.com/
- Qwen2.5-Coder: https://ollama.com/library/qwen2.5-coder
- GitHub Spec Kit: https://github.com/github/spec-kit
- Spring PetClinic: https://github.com/spring-projects/spring-petclinic

Third-party frameworks, libraries, and sample projects remain subject to their respective licenses.

## 26. GitHub Repository

Project source code:

https://github.com/Hemanth0103/ChangeLens-AI

## 27. Academic Purpose

This application was developed as an academic software design project for the Software Design I course at Purdue University Northwest.

The project demonstrates practical application of software architecture, modular design, static source code analysis, graph-based algorithms, full-stack development, software testing, and AI integration.

---

**ChangeLens AI**

Developed by Hemanth Gangavarapu and Puja Battina.

Purdue University Northwest | Fall 2026

**Understand the impact before changing the code.**
