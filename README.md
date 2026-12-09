1. Which of your files are Client Components, and why?
The files that use "use client" are Client Components because they need to handle user interactions, such as typing in the search box and updating the displayed list.
2. Why is your /projects page not a Client Component?
The /projects page is a Server Component because it gets and displays the project list on the server. It does not need "use client" because it does not directly handle user interactions.
3. How does the list get from the server page to the search box?
The /projects page imports the project list from lib/projects.ts and passes it to ProjectSearch using a prop called projects. The search box receives the list and filters it when the user types.
