In this course we will create a complete console application project.

> The full project can be found in the `Kuchulem.DotNet.Dependencies.Demo` assembly, [here](https://github.com/Kuchulem/DotNet.DependencyInjection/tree/master/Kuchulem.DotNet.DependencyInjection.Demo).

The console application will display the values of a numerical seqence.

We will ask the user the number of values to display (iterations of the sequence).

> A numerical sequence is a mathematical tool that is defined by one or more initial values and a mathematical operation to perform on the previous values to find the next one.

As we want everybody to be able to use the application we will add an internationalization module to translate it.

> As I only speak french and english, we will translate it only in those two languages. Feel free to add the languages your want.
>
> For convenience everything will be hard coded.
>
> The course is about dependency injection, not translations. You will find very usefull and powerfull libraries for that.

# What do we need to start ?

## VS project

This is a console app, so we will need to create a console project in Visual Studio (or any c# IDE you use)

As any console app, you will have a program class : 

```csharp
using Kuchulem.DotNet.DependencyInjection.Demo.Services;
using System;

namespace DependencyInjectionDemo
{
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

## Services interfaces

Let's start by the interfaces. Wroking with the interfaces first will help us understand what we need from the program point of view to find our solution. 

### Numerical sequence service interface

We want to create a program that displays the values of a numerical sequence. So we want a service that displays a numerical sequence.

So we will need to get the name of the sequence (for display), the list of initial values and a method to get the next values.

```csharp
using System;
using System.Collections.Generic;

namespace DependencyInjectionDemo.Services
{
    /// Interface for numerical sequence services
    interface INumericalSequenceService
    {
        /// Will provided the name of the sequence
        string SequenceName { get; }

        /// Any numerical sequence as initial values to 
        ///start the computing of the following values
        List<int> InitialValues { get; }

        /// Will return the next value from the sequence
        int Next();
    }
}
```

### Translation service interface

The program will be translated. We need to set a `Culture` and a method to translate the strings.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Text;

namespace DependencyInjectionDemo.Services
{
    /// Interface for translation service
    interface II18nService
    {
        /// The culture currently set
        CultureInfo Culture { get; }

        /// Sets the culture
        void SetCulture(CultureInfo culture);

        /// Translates string
        string Translate(string token);

        /// Translates a string for particular culture
        string Translate(string token, CultureInfo culture);
    }
}
```

## implementations

Let's implement the services interfaces.

## Numerical sequence

We can implement any numerical sequence. We will choose the well known Fibonacci Sequence.

> The Fibonacci sequence is defined this way :
> - The initial values are 0 and 1.
> - A value is obtained by the addition of the two previous values. (That's why we need to initialize with two values). ie : 
>   - first iteration : 0 (initial value)
>   - second iteration : 1 (initial value)
>   - third iteration : 1 (0 + 1)
>   - fourth iteration : 2 (1 + 1)
>   - fifth iteration : 3 (1 + 2)

the implementation will be :

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace DependencyInjectionDemo.Services
{
    class FibonacciService : INumericalSequenceService
    {
        public List<int> ComputedValues { get; }

        public string SequenceName => "Fibonacci Sequence";

        public FibonacciService()
        {
            ComputedValues = new List<int> { 0, 1 };
        }

        public int Next()
        {
            var value = ComputedValues[ComputedValues.Count - 1] + ComputedValues[ComputedValues.Count - 2];

            ComputedValues.Add(value);

            return value;
        }
    }
}
```

## Translations

We will build a in-memory translation service. It will contain all translations hard-coded, for simplicity

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Text;

namespace DependencyInjectionDemo.Services
{
    class InMemoryI18nService : II18nService
    {
        private CultureInfo defaultCulture;

        private readonly Dictionary<(CultureInfo culture, string token), string> translations;

        public CultureInfo Culture => defaultCulture;

        public InMemoryI18nService()
        {
            translations = new Dictionary<(CultureInfo culture, string token), string>
            {
                { (new CultureInfo("en"), "Welcome"), "Welcome to the demo of Kuchulem's dependency injection !" },
                { (new CultureInfo("fr"), "Welcome"), "Bienvenue sur la démo de l'injection de dépencences de Kuchulem !" },
                // other translations will go there
            };
        }

        public void SetCulture(CultureInfo culture)
        {
            if (culture is null)
            {
                throw new ArgumentNullException(nameof(culture));
            }

            defaultCulture = culture;
        }

        public string Translate(string token)
        {
            return Translate(token, defaultCulture ?? CultureInfo.InvariantCulture);
        }

        public string Translate(string token, CultureInfo culture)
        {
            var tokenWithCulture = (culture, token);
            if (translations.ContainsKey(tokenWithCulture))
            {
                return translations[tokenWithCulture];
            }

            return token;
        }
    }
}
```

# Put it all toguether

We will need to register our dependencies.

Fist of all let's create a `InitServices` method in our program class.

> This is not mandatory, I just like to separate things.


```csharp
using DependencyInjectionDemo.Services;
using System;

namespace DependencyInjectionDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            InitServices();
        }

        // We register the services with the Singleton and Register Methods
        private static void InitServices()
        {
            // The Singleton method will register the InMemoryI18nService as the implementation of II18nService
            // Each time the dependency will be resolved, it will always return the same instance  
            DependencyInjectionService.Singleton<II18nService, InMemoryI18nService>();
            
            // The Register method will register the FibonacciService as the implementation of INumericalSequenceService
            // Each time the dependency will be resolved, it will always return a different instance
            DependencyInjectionService.Register<INumericalSequenceService, FibonacciService>();
        }
    }
}
```

## Adding a service to run the program

Le'ts write a service that will run the whole program:

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Text;

namespace DependencyInjectionDemo.Services
{
    class NumericalSequenceProgramService
    {
        private readonly INumericalSequenceService sequenceService;
        private readonly II18nService i18nService;

        public NumericalSequenceProgramService(INumericalSequenceService sequenceService, II18nService i18nService)
        {
            this.sequenceService = sequenceService;
            this.i18nService = i18nService;
        }

        public void Run()
        {
            // make the magic append
            // see the demo project for more info :)
        }
    }
}
```

Note that this service does not extend an interface.

We will resolve its dependencies using the `Inject<T>` method of the dependency service.

```csharp
using DependencyInjectionDemo.Services;
using System;

namespace DependencyInjectionDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            InitServices();

            // The Inject method, will build the NumericalSequenceProgramService class
            // and inject its dependencies 
            var programService = DependencyInjectionService.Inject<NumericalSequenceProgramService>();

            // Lets run the service
            programService.Run();
        }

        private static void InitServices()
        {
            DependencyInjectionService.Singleton<II18nService, InMemoryI18nService>();
            DependencyInjectionService.Register<INumericalSequenceService, FibonacciService>();
        }
    }
}
```

Here we are, have fun !