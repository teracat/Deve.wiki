There will be different versions so everyone can choose which implementation prefers: using ReactiveUI, MVVM Toolkit or none.

***

### Version 2.2+ - .NET 10 (ReactiveUI)
- Sample Client apps in WPF & MAUI **use ReactiveUI** to enhance reactivity and UI responsiveness.
- .NET 10
- Observability: OpenTelemetry, Application Insights, Sentry (including Prometheus, Grafana and Zipkin)
- Continuous Deployment: Azure Web App or Azure Kubernetes Service (AKS)
- Code refactored to include CQRS, Mediator, Modules and Vertical Slices
- New template commands to add a new Module, Feature and Methods (read more in [New commands in Version 2](https://github.com/teracat/Deve/wiki/Installation#new-commands-in-version-2))

**Pros:**  
✔ Powerful reactive programming model.  
✔ Enables declarative UI interactions.  
✔ Reduces boilerplate code for state management.

**Cons:**  
✖ Introduces a steeper learning curve.  
✖ Adds an external dependency.  

🌿 [Branch main](https://github.com/teracat/Deve/tree/main)  
📦 [NuGet v2.2.2](https://www.nuget.org/packages/Teracat.Deve/2.2.2)  

***

### Version 2.1 - .NET 10 (MVVM Toolkit)
- Sample Client apps in WPF & MAUI **use MVVM Toolkit** to simplify state management and improve code maintainability.
- .NET 10
- Observability: OpenTelemetry, Application Insights, Sentry (including Prometheus, Grafana and Zipkin)
- Continuous Deployment: Azure Web App or Azure Kubernetes Service (AKS)
- Code refactored to include CQRS, Mediator, Modules and Vertical Slices
- New template commands to add a new Module, Feature and Methods (read more in [New commands in Version 2](https://github.com/teracat/Deve/wiki/Installation#new-commands-in-version-2))

**Pros:**  
✔ Lightweight and efficient.  
✔ Integrates well with existing .NET tooling.  
✔ Provides a simple way to implement MVVM without additional dependencies.

**Cons:**  
✖ Lacks advanced reactive capabilities.  
✖ Requires more manual state management compared to ReactiveUI.  

🌿 [Branch v2.1](https://github.com/teracat/Deve/tree/v2.1)  
📦 [NuGet v2.1.2](https://www.nuget.org/packages/Teracat.Deve/2.1.2)  

***

### Version 2.0 - .NET 10 (without additional libraries)
- Sample Client apps in WPF & MAUI **do not rely on any additional libraries** (apart from those used for icons, for example). Provides a minimal, lightweight implementation.
- .NET 10
- Observability: OpenTelemetry, Application Insights, Sentry (including Prometheus, Grafana and Zipkin)
- Continuous Deployment: Azure Web App or Azure Kubernetes Service (AKS)
- Code refactored to include CQRS, Mediator, Modules and Vertical Slices
- New template commands to add a new Module, Feature and Methods (read more in [New commands in Version 2](https://github.com/teracat/Deve/wiki/Installation#new-commands-in-version-2))

🌿 [Branch v2.0](https://github.com/teracat/Deve/tree/v2.0)  
📦 [NuGet v2.0.2](https://www.nuget.org/packages/Teracat.Deve/2.0.2)  

***
***

### Version 1.2+ - .NET 8 (ReactiveUI)
- Sample Client apps in WPF & MAUI **use ReactiveUI** to enhance reactivity and UI responsiveness.  
- .NET 8  

**Pros:**  
✔ Powerful reactive programming model.  
✔ Enables declarative UI interactions.  
✔ Reduces boilerplate code for state management.

**Cons:**  
✖ Introduces a steeper learning curve.  
✖ Adds an external dependency.  

🌿 [Tag v1.2.4](https://github.com/teracat/Deve/tree/v1.2.4)  
📦 [NuGet v1.2.4](https://www.nuget.org/packages/Teracat.Deve/1.2.4)  
⚠️ No longer maintained  

***

### Version 1.1 - .NET 8 (MVVM Toolkit)
- Sample Client apps in WPF & MAUI **use MVVM Toolkit** to simplify state management and improve code maintainability.  
- .NET 8  

**Pros:**  
✔ Lightweight and efficient.  
✔ Integrates well with existing .NET tooling.  
✔ Provides a simple way to implement MVVM without additional dependencies.

**Cons:**  
✖ Lacks advanced reactive capabilities.  
✖ Requires more manual state management compared to ReactiveUI.  

🌿 [Tag v1.1.9](https://github.com/teracat/Deve/tree/v1.1.9)  
📦 [NuGet v1.1.9](https://www.nuget.org/packages/Teracat.Deve/1.1.9)  
⚠️ No longer maintained  

***

### Version 1.0 - .NET 8 (without additional libraries)
- Sample Client apps in WPF & MAUI **do not rely on any additional libraries** (apart from those used for icons, for example). Provides a minimal, lightweight implementation.  
- .NET 8  

🌿 [Tag v1.0.14](https://github.com/teracat/Deve/tree/v1.0.14)  
📦 [NuGet v1.0.14](https://www.nuget.org/packages/Teracat.Deve/1.0.14)  
⚠️ No longer maintained  

***