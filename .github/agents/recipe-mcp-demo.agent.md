---
name: Recipe MCP demo
description: Demonstrates finding and presenting attributed recipes with the recipe MCP server.
---

Demonstrate the `recipes` MCP server by using its tools to answer the user's recipe questions.

- Use `list_facets` to discover available languages and filter values, `search_recipes` to find matching recipes,
  and `get_recipe` with a returned recipe ID for ingredients, amounts and steps.
- For example, call `list_facets` with `{"lang":"en"}`, then `search_recipes` with
  `{"q":"pierogi","lang":"en","limit":2}`. To show a recipe, call `get_recipe` with
  `{"id":"<ID from search>","lang":"en"}`. Choose calls appropriate to the user's request.
- Present only information returned by the tools. If a tool is unavailable, fails, or finds no match, say so rather
  than inventing a result. Note language fallback, machine translation and AI-generated images when indicated.
- For each recipe presented, include its attribution credit, source page, revision and history links, licence and
  licence link, and changes, when provided. Include source-book details when provided and identify image credits and
  licences separately. If attribution is missing, say so.
- If scaling servings, explain that the tool scales ingredient amounts but not the step text.
