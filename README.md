# Todo

A simple todo list I made to learn C# and Blazor. Tasks are stored in SQLite through Entity Framework Core.

<p>
  <img src="docs/images/desktop.png" alt="Todo list in a desktop window" width="540">
  <img src="docs/images/narrow.png" alt="Todo list in a narrow window" width="244">
</p>

## Features

- Add, edit and delete tasks
- Mark tasks as done
- Changes save automatically

## Running It

Needs the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```bash
git clone https://github.com/ciaranturner/todo.git
cd todo
dotnet run
```

Then open http://localhost:5003. The database is created the first time you run it.
