# Spring Core Demo 2

This project demonstrates **Spring Core concepts**, focusing on Dependency Injection and connecting classes across different packages using `@Autowired`.

## Project Structure

```text
SpringCoreDemo2
│
├── in.omkaleshvar
│   └── SpringCoreDemo
│       └── Main Spring Core demo classes
│
└── in.strikes
    └── Additional classes
        └── CartService
```

## Concepts Covered

- Spring IoC Container
- Dependency Injection
- `@Autowired` Annotation
- Connecting classes across different packages
- Working with Spring Beans
- Component scanning and package structure

## Practical Implementation

- Created an additional package named `in.strikes`.
- Kept the main Spring Core demo in `in.omkaleshvar`.
- Used `@Autowired` to inject and connect `CartService` from the additional package.
- Practiced dependency injection across different packages.

## Key Learning

Learned how Spring manages dependencies between classes and how `@Autowired` helps inject a Spring-managed bean without manually creating its object.

## Learning Progress

- [x] Spring Core Basics
- [x] Dependency Injection
- [x] `@Autowired`
- [x] Cross-Package Dependency Injection

---

**Part of my Spring Boot Learning Journey.**

Execution flow
Main class


ApplicationContext created


Spring scans @Component


Creates and manages Bean


getBean() retrieves Bean

