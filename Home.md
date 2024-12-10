### Welcome to the ViMoTest Wiki!

This repository hosts the implementation of **ViMoTest**, a novel and robust approach for automated testing that combines the modern software development techniques Behavior-driven Development (BDD), ViewModels, and Projectional Languages to make GUI testing faster, framework-independent, and more maintainable.  

<img src="https://github.com/user-attachments/assets/abbd4a3f-937a-42a4-9a46-3cd9ac17fda2" width=50% height=50%>

ViMoTest is designed to address common challenges in GUI-based testing, such as fragility and dependency on specific UI frameworks. By leveraging a unique combination of methodologies, ViMoTest ensures tests are **executable specifications**, focusing on **robustness**, **speed**, and **clarity**.  

---

### What is ViMoTest?  
ViMoTest is built on three core principles:  

1. **Behavior-driven Development (BDD)**  
   ViMoTest uses BDD principles, structuring tests in the familiar format of **Given, When, Then**. This makes test cases easy to read and understand, serving as both **tests** and **specifications**.  

2. **ViewModel Pattern**  
   Inspired by the **Model-View-ViewModel (MVVM)** architecture, ViMoTest focuses on testing the **ViewModel layer**, which abstracts the information presented in the UI.  
   - **Why ViewModels?**  
     Testing ViewModels isolates view logic from specific UI frameworks, ensuring:  
     - Framework independence  
     - Faster and more stable tests  
     - Reduced maintenance costs  

3. **Projectional Domain-Specific Languages (DSLs)**  
   ViMoTest employs **projectional DSLs** to represent GUI elements and interactions in a structured and intuitive way. JetBrains MPS is used to model these elements, enabling:  
   - Precise, framework-independent representations of GUIs  
   - Visualization of domain elements like buttons and tables as they are intended  
   - A streamlined modeling experience  

---

### Why ViewModel-based Testing?  
**ViewModel-based Testing** is an automated testing approach that targets the **ViewModel abstraction layer**. This layer handles the **logic and data** displayed in the user interface (UI), making it a stable and reusable point for testing.  

By focusing on ViewModels, ViMoTest addresses the limitations of traditional GUI testing:  
- **Reduces Fragility**: Tests are less affected by UI changes.  
- **Improves Speed**: Testing the ViewModel is faster than interacting with a full UI.  
- **Framework Independence**: Enables cross-platform testing without depending on specific UI frameworks.  

---

### Explore and Get Started!  
Use this repository to dive into the future of robust, framework-independent GUI testing. Start exploring ViMoTest’s implementation, documentation, and examples to see how it can transform your testing practices.  

Welcome to the next step in automated testing! 🎉  