# Task Manager & Team Collaboration

A responsive web-based task management application developed as a university team project at Vistula University. The application allows users to create, manage, organize, and track tasks using a Supabase PostgreSQL database and REST API.

## Live Application

**GitHub Pages:**  
https://vistula-team-project-73495.github.io/vistula-task-manager-extended/

## GitHub Repository

https://github.com/vistula-team-project-73495/vistula-task-manager-extended

## Project Information

- **Course:** Team Project – IT
- **University:** Vistula University
- **Project type:** Web Application
- **Main student:** Student ID 73495
- **Team member:** Student ID 73588

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)
- Supabase
- PostgreSQL
- Supabase REST API
- Git and GitHub
- GitHub Pages

## Main Features

- Create new tasks.
- View the task list.
- Edit existing tasks.
- Delete tasks.
- Mark tasks as completed or incomplete.
- Organize tasks using categories.
- Store task data in a Supabase PostgreSQL database.
- Retrieve and update data through the Supabase REST API.
- View task statistics and progress.
- Display task distribution by category.
- Responsive user interface.

## Project Structure

The project contains the following main files:

- `index.html` – Main application page.
- `statistics.html` – Statistics and progress page.
- `style.css` – Application styling.
- `app.js` – Main task management functionality.
- `statistics.js` – Statistics functionality.
- `config.json` – Supabase connection configuration.
- `README.md` – Project documentation.

## Database Structure

The application uses Supabase with a PostgreSQL database.

The database contains two main tables:

### 1. categories

Stores task categories, including:

- University
- Work
- Personal

### 2. tasks

Stores task information and references the corresponding category through the `category_id` foreign key.

The relationship between the tables allows tasks to be organized and displayed by category.

## Supabase Configuration

The application connects to Supabase using the project URL and publishable key.

The `config.json` file contains the connection configuration:

```json
{
  "supabaseUrl": "YOUR_SUPABASE_PROJECT_URL",
  "supabasePublishableKey": "YOUR_SUPABASE_PUBLISHABLE_KEY",
  "tableName": "tasks"
}
```

Replace the example values with the appropriate Supabase project URL and publishable key.

**Security note:** The publishable key is intended for client-side use. Database access must be protected using appropriate Row Level Security (RLS) policies.

## REST API Integration

The application communicates with Supabase through its REST API.

The REST API is used to:

- Retrieve tasks from the database.
- Create new tasks.
- Update existing tasks.
- Delete tasks.
- Retrieve task categories.
- Generate statistics based on stored task data.

The application uses HTTP requests to interact with the database.

## Statistics Page

The application includes a separate statistics page.

It displays:

- Total number of tasks.
- Number of completed tasks.
- Number of incomplete tasks.
- Task completion percentage.
- Distribution of tasks by category.
- Overall task progress.

The statistics are retrieved from the Supabase database.

## Running the Project Locally

1. Clone or download the repository.
2. Open the project folder.
3. Configure the Supabase connection in `config.json`.
4. Run the project using a local development server.
5. Open `index.html` in your browser through the local server.

A local development server is recommended because the application loads configuration data from a JSON file.

## Deployment

The application is deployed using GitHub Pages.

**Live URL:**  
https://vistula-team-project-73495.github.io/vistula-task-manager-extended/

The website is published from the `main` branch using the root directory.

## Team Collaboration – Pull Requests

The project includes contributions from both team members through GitHub Pull Requests.

### My Contribution – Student ID: 73495

Implemented the statistics functionality in the partner's repository.

**Pull Request:**  
https://github.com/DaniyarTolubaev/vistula-task-manager-extended/pull/1

**Status:** Merged

### Partner's Contribution – Student ID: 73588

Contributed REST API testing documentation and related project updates to this repository.

**Pull Request:**  
https://github.com/vistula-team-project-73495/vistula-task-manager-extended/pull/1

**Status:** Merged

Both contributions were submitted through GitHub Pull Requests and merged into the respective main branches.

## Conclusion

The project demonstrates the development of a web-based task management application with persistent database storage, REST API integration, task organization, and statistics functionality.

It also demonstrates practical experience with Git, GitHub collaboration, Pull Requests, Supabase, PostgreSQL, and web application deployment using GitHub Pages.

---

**Student ID:** 73495  
**Team Member Student ID:** 73588  
**University:** Vistula University
