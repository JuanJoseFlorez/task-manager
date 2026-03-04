# 📋 Task Manager

A modern task manager built with **React 19**, **TypeScript**, and **Vite**, leveraging advanced React patterns like `useReducer`, `useState`, and custom hooks. The application provides an intuitive and responsive interface for managing your daily tasks.

## 🌐 Live Demo

👉 **[Check out the demo](https://juanflorez-task-manager.netlify.app/)**

## ✨ Features

- ✅ **Add tasks** - Create new tasks with a simple input field
- ✓ **Mark as completed** - Check off completed tasks with a checkbox
- 🗑️ **Delete tasks** - Remove tasks you no longer need
- 📊 **Progress tracking** - Visualize your progress with a progress bar
- 💾 **localStorage persistence** - Tasks are automatically saved
- 📱 **Responsive design** - Works perfectly on any device
- 🎨 **Modern interface** - Clean UI with Tailwind CSS and Shadcn/ui components
- ✨ **Zod validation** - Robust state validation

## 🏗️ Tech Stack

### Main Dependencies

- **React 19.2.0** - Modern UI library
- **TypeScript** - Static typing
- **Vite 7.3.1** - Ultra-fast build tool
- **Tailwind CSS 4.2.0** - Utility-first CSS framework
- **Shadcn/ui** - Accessible components
- **Lucide React** - Modern icon library
- **Zod** - Schema validation

### Development Tools

- **ESLint** - Code linting
- **TypeScript ESLint** - TypeScript support for ESLint
- **Vite React Plugin** - HMR for React

## 🎯 React Concepts Used

### useReducer

The application uses `useReducer` to manage the global state of tasks. This hook is ideal for complex state with multiple actions:

```typescript
const [state, dispatch] = useReducer(taskReducer, getTasksInitialState());
```

**Available actions:**

- `ADD_TODO` - Adds a new task
- `TOGGLE_TODO` - Marks/unmarks task as completed
- `DELETE_TODO` - Removes a task

### useState

Manages local state for the input field of new tasks:

```typescript
const [inputValue, setInputValue] = useState("");
```

### useEffect

Syncs state with localStorage whenever it changes:

```typescript
useEffect(() => {
  localStorage.setItem("tasks-state", JSON.stringify(state));
}, [state]);
```

## 📁 Project Structure

```
src/
├── tasks/
│   ├── TaskApp.tsx              # Main component
│   └── reducer/
│       └── tasksReducer.ts      # Reducer logic and types
├── components/
│   └── ui/                      # Shadcn/ui components
│       ├── button.tsx
│       ├── card.tsx
│       ├── checkbox.tsx
│       └── input.tsx
├── lib/
│   └── utils.ts                 # Utility functions
├── main.tsx                     # Entry point
└── index.css                    # Global styles
```

## 🚀 Installation & Usage

### 1. Clone or download the project

```bash
git clone <repository-url>
cd tasks-app
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### 4. Build for production

```bash
npm run build
```

### 5. Lint with ESLint

```bash
npm run lint
```

### 6. Preview production build

```bash
npm run preview
```

## 📝 How to Use

1. **Add task**: Type the task name in the input field and press Enter or click the "+" button
2. **Complete task**: Click the checkbox to mark a task as completed
3. **Delete task**: Click the trash icon to remove a task

## 🔐 Validation & Persistence

- **Zod Schema**: State is validated against a schema to ensure data integrity
- **localStorage**: Tasks are automatically persisted to localStorage
- **Error recovery**: If the saved state is corrupted, the app restarts cleanly

## 🎨 Components Used

- **Input** - Input field for new tasks
- **Button** - Button to add and delete tasks
- **Checkbox** - To mark tasks as completed
- **Card** - Main UI containers

## 📊 Application State

```typescript
interface TaskState {
  todos: Todo[]; // Array of tasks
  length: number; // Total number of tasks
  completed: number; // Completed tasks count
  pending: number; // Pending tasks count
}

interface Todo {
  id: number; // Unique ID (timestamp)
  text: string; // Task description
  completed: boolean; // Completion status
}
```

## 🔗 Advanced Features

- **State immutability**: The reducer returns new state without mutating the previous one
- **Dynamic progress bars**: Updates in real-time
- **Visual effects**: Smooth transitions and hover states
- **Input validation**: Only adds non-empty tasks

## 📦 Available Scripts

| Script            | Description                                   |
| ----------------- | --------------------------------------------- |
| `npm run dev`     | Starts development server with HMR            |
| `npm run build`   | Compiles TypeScript and builds for production |
| `npm run lint`    | Runs ESLint on all code                       |
| `npm run preview` | Previews the production build                 |

## 🎓 Key Learning Outcomes

This project demonstrates:

- ✅ Advanced use of `useReducer` for state management
- ✅ Immutability patterns in JavaScript
- ✅ Integration with `localStorage`
- ✅ Validation with Zod
- ✅ TypeScript for type-safety
- ✅ Modern functional components
- ✅ React hooks and best practices
- ✅ Responsive design with Tailwind CSS
