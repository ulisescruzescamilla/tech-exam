# Herramientas utilizadas
- Claude code: Para definir reglas de estilo del código, buenas practicas, uso de la jerarquía de carpetas y planear la implementación de cada feature.

- Agentes de Claude code: Para dar retroalimentación con unit test, jerarquía del proyecto, buenas practicas y auditoría.

# Promts que le dieron valor al proyecto:

 Now let's create some rules, define best practices on CLAUDE.md, schaffolding, API connection using axios, every function should be documentated and explain      
  functions using agent for best practices.

Now let's start with a login feature, make a new git branch feature/login, so create a new page and make a login form use the current pallet colors or basic      
  schema focus on validate user and password (Add rule on CLAUDE.md to always make validations using zod) define a behavior disable submit button when send form    
  and add a spinner inside submit button. Send payload to backend use an env var to define url but use http://localhost:3000 by default, handle error response and  
  show errors and reset status form (make a CLAUDE.md update to make a rule for always use react-hook-form for handler and validate forms) 

# Algo que la IA hizo mal y cómo lo corregiste.

Error de CORS al enviar datos del login al backend, lo arreglé definiendo reglas proxy en vite.config.ts para que los request se enviaran al mismo dominio y luego llegaran al backend.

# Algo que decidiste no delegar a la IA y por qué.

Pruebas e2e y de integración, para un inicio es mejor serciorarse que el flujo esté actuando adecuadamente integrando todo el flujo en este caso ambos proyectos frontend y backend.
