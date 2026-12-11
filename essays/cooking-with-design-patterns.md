---
layout: essay
type: essay
title: "Cooking with Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-07
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Typescript / Javascript
---

<div class="text-center p-4">
  <img width="500px" src="../img/design-patterns/design-patterns.webp">
</div>

Imagine yourself as an amateur cook in your own home. You're trying to cook a meal for your family, but without following a proper recipe, you just end up throwing ingredients together in a cramped kitchen until something works out. This process would be acceptable if you were making a meal for yourself; however, you are feeding your family, who are home for the holidays. Following this process leads to a disaster: you spend too much time mixing and trying different ingredients together to create a great-tasting meal. As a result, you're exhausted, and the meal presentation is below average in the eyes of your family (though the taste might end up being amazing to them).

On the other hand, let's put ourselves into the shoes of a professional cook at a luxurious restaurant. The restaurant is bustling and busy, with many people coming in to eat and celebrate with their families for the holidays. As you observe the employees in the kitchen (which has an open window where you can see them cooking), you notice that they all follow a steady process: orders are being printed, pans are sizzling, and yet nobody is bumping into each other or yelling for basic directions. Everyone knows what they are doing, and they are all doing it efficiently and in an orderly fashion.

Just as professional kitchens rely on standardized stations, workflows, and communication consistency, scalable software relies on design patterns for organizing code when building a project.

## From Chaos to Brigade: The Anatomy of a Pattern
To understand what design patterns actually are, it helps to separate what they do from the other tools in a developer's pantry. A design pattern is not a pre-packaged frozen meal that you heat up (or in technical terms, a third-party library or framework that you simply import), nor is it a specific recipe (an application's business logic). Instead, design patterns are the culinary prep station and the kitchen brigade system: standardized ways of organizing stations, delegating responsibilities, and routing ingredients so that the kitchen runs predictably no matter what is on the menu.

Just as a French chef named Auguste Escoffier revolutionized kitchens by dividing labor into specialized stations (grill, pastry, sauce, expediter), software engineers cataloged classic patterns across three main categories: creational, structural, and behavioral. Creational refers to how objects are instantiated, structural refers to how components are assembled, and behavioral refers to how objects communicate.

Beyond saving developers from reinventing architectural wheels, these patterns establish a vital shared vocabulary. When a line cook shouts "Behind!" or "All day on the risotto!", the entire crew immediately understands the state of the room without needing further discussion. Similarly, when a developer labels a module a Factory or an Observer, every teammate instantly grasps its role, boundaries, and behavior.

## Running the Line in Manoa Notes Exchange
When our team began building the Manoa Notes Exchange project, we quickly realized that stuffing React components, CSS styles, and user permissions into the same files would create the coding equivalent of a single chef trying to wash dishes, take orders, and sear steaks simultaneously. Instead, we organized the codebase around three core design patterns that each governed a specific station on the line.

First, a great restaurant separates food preparation in the back-of-house from plating and presentation in the dining room. While Manoa Notes Exchange does not implement Model-View-Controller (MVC) in the strictest sense, our architecture is directly inspired by its separation of responsibilities. Prisma defines our database models and handles queries inside server-rendered pages, acting as the pantry and raw ingredients. React components styled with Bootstrap and shared or page-level CSS serve as the plated presentation shown to students. Meanwhile, Next.js routing, NextAuth session checks, and server actions operate as the head chef and front-of-house coordinators deciding what gets prepared and who is authorized to order it. Keeping these stations distinct meant teammates could refine presentations and layouts without unnecessarily touching data queries or permission logic.

Second, every commercial kitchen relies on a single central walk-in refrigerator; if every line cook maintained their own mini-fridge with conflicting ingredients, inventory would quickly become a nightmare. In Manoa Notes Exchange, our database connection needed that same discipline. Constructing a brand-new database client at every call site across the application would waste resources. Instead, our prisma module creates and exports a shared, module-level client so application code can reuse it across requests. Within a single server runtime, this operates in a Singleton-like fashion, giving every server-rendered page and server action a shared access point to the pantry. Meanwhile, authentication stays cleanly decoupled in its own NextAuth configuration, providing session identity and permission context wherever a station needs to verify a user.

Finally, a kitchen needs a reliable way to let the dining room know when an order has changed. Rather than wiring up a live intercom that broadcasts every kitchen movement to every table simultaneously (similar to an Observer pattern), our frontend uses a targeted plating workflow built on React's state-driven rendering and Next.js route revalidation. When a student submits or updates a note, the server action processes the mutation and revalidates the relevant routes, prompting client components to refresh and pull the newly rendered server data. Like an expediter re-plating a specific table's order as soon as the kitchen finishes an update, this keeps the interface accurate right after an action without the overhead of live broadcasts to every open page or user.

## Passing the Taste Test
When diners sit down at a great restaurant, they never see the brigade system, the ticket rails, or the cooking area. They simply enjoy a meal that arrives hot, accurate, and on time. Good software architecture works the exact same way. Students logging into Manoa Notes Exchange to browse study guides have no idea that an MVC-inspired split is keeping Bootstrap styling separate from Prisma queries, that a shared module-level client is streamlining database access, or that Next.js route revalidation is refreshing their view after every mutation. Instead, they simply experience a platform that feels organized, responsive, and dependable. Building this project with our team taught us that engineering software that persists through real-world collaboration requires intentional structure. By learning to cook with design patterns, we moved past getting a single feature out the door and learned how to run a kitchen built to handle any rush.

## AI Usage
I utilized Google Gemini for this essay to brainstorm ideas for creative metaphors and analogies, ultimately landing on the restaurant analogy. Additionally, AI was used for grammar checks, paragraph flow, and potential redundancy edits.