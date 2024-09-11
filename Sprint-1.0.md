# 1. Backlog and architecture updates
As of the changes made to backlog, the main changes are:
- 3 new requirements added: #17, #18 and #19. They go around other existing requirement, they were necessary to the project because we planned to give some features that weren't documented.  
- 1 deleted requeriment: #7. It was redundant to one of the other requirements, so it didn't give any extra value to our project.
- We changes the language of the requirements to english, as it's necessary to our delivery.

On the other hand, we made some changes to architecture, we as a team had a meeting where we refined our existing project diagrams, more specifically the class diagram and DB diagram.
![image](https://github.com/user-attachments/assets/f00af938-c233-4b23-9cbd-cf977dbb8a8b)
![image](https://github.com/user-attachments/assets/e27c1c60-3d11-4302-9903-6966ebc79dc7)


# 2. Meetings evidence
We decided to create a different wiki to post all the evidences of our meetings as a team, as well as the meetings with our product owner.
This decision was made because the different images and dates can be a little difficult to read on a single wiki, along with all the other content belonging to this sprint.
You can find the wiki here: [Meetings evidence](https://github.com/jsuarezb1808/IntelligenceWay/wiki/Meetings-evidence)
# 3. Plan de Negocios -> Daniel Garcia
# 4. Functional prototypes
 [Functional Prototype Figma](https://www.figma.com/proto/U6RuyzkDBVtu0mB8v2fRH7/Figma-basics?node-id=601-12&node-type=frame&t=KZuMRhD62IfMZPv4-1&scaling=min-zoom&content-scaling=fixed&page-id=1669%3A162202&starting-point-node-id=601%3A12)
# 5. Diseño de casos de prueba funcionales -> Jhesid 
# 6. Software Quality Checklist

## Static Code Analysis

### SonarQube:
We decided to use this tool for static code analysis as it is one of the most popular options, offering comprehensive and detailed analysis. Additionally, it has a very active community. It supports multiple programming languages, which will be useful for us, and also offers easy integration.

## Naming Standards

### Project Structure

#### Backend (Django)
- Framework: Django
- Language: Python
- File Structure:
  - Main Folder: `IntelligenceWay/`
  - Application Folder: `route/`

#### Templates
- base.html
- index.html

#### Frontend (React)
- Framework: React
- Language:JavaScript
- File Structure:
  - Public Folder: `public/`
    - index.html
    - robots.txt
  - Source Code Folder: `src/`

### Configuration and Dependencies

#### Backend (Django)
- Configuration File: `IntelligenceWay/settings.py`
- Dependencies: `requirements.txt`
  - django
  - djangorestframework
  - Bootstrap

#### Frontend (React)
- Configuration File: `package.json`

## Coding Standards

#### Backend (Django)
- Language: Python
- Structure: Modular, following Django's standard structure with centralized configuration in `settings.py`.

#### Frontend (React)
- Language: JavaScript
- Structure: Modular, following the standard Create React App structure with separated components and styles.