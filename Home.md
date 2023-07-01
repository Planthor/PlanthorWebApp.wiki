Welcome to the Planthor_ClientFrontEndWebApp wiki!
# Introduction

# Using Front End Wiki Page

# Coding convention
Project structure: <https://kit.svelte.dev/docs/project-structure>
* naming a row: lower case (ex: about, products)
* naming a component: pascal case (ex: Header.svelte, Navigation.svelte, ProgressBar.svelte) => <Header />

editor config:
* charset= utf-8
* indent_style : space
* indent_size: 2
* max_line_length=80
* end_of_line: lf
* html_space_inside_emty_tag


**Html format:**
*  indent 2
*  has space inside empty tag (ex: <Header/> => should <Header />)
```html
   <ul>
     <li>Fantastic</li>
     <li>Great</li>
   </ul>
```
    

**Css format:**
*  indent 2
```css
.example {
   color: blue;
 }
```

**Type script:**
*  indent 2
*  using camelCase to name function:
*  function should using ES6 syntax (ex: const functionName = (params:type)=>{})
*  use undefined instead null

**Comments:**
* Use JSDoc style comments for functions, interfaces, enums, and classes.

**String:**
* using double quotes





