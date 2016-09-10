# First things first

This library represent simple way to manage validators that you have created with the great [FluentValidation] (https://github.com/JeremySkinner/FluentValidation). The main idea is to provide you with possibility to register and resolve validators based on type you want to validate.

If you are not familiar with **FluentValidation** concepts I highly recommend you to visit it's [repository] (https://github.com/JeremySkinner/FluentValidation) and read wiki if needed, because current library based on it's features.

If you just want to get quick start without extra information - visit [main page] (https://github.com/mishani0x0ef/FluentValidation.Configuration) and look at example.

# How to read wiki

I suggest you to start with [Validation Concept] (https://github.com/mishani0x0ef/FluentValidation.Configuration/wiki/Validation_Concept) to get acquainted with some base points. It will give you advices how to design your validation configuration.

Then you can go deeper and read more about structural parts of the [Validation Concepts] (https://github.com/mishani0x0ef/FluentValidation.Configuration/wiki/Validation_Concepts), their purpose and examples of usage. You also can find answers for some specific questions there.

# FAQ

Lets cover some main question.

## Why do you need FuentValidation.Configuration?

[FluentValidation] (https://github.com/JeremySkinner/FluentValidation) library provide abilities to create powerful validators. However storing and resolving validators are out of library's scope.

**FluentValidation.Configuration** cover that blank by providing you with functionality to store and get validators. And as you will see in [Validation Concept] (https://github.com/mishani0x0ef/FluentValidation.Configuration/wiki/Validation_Concepts) chapter it allow you to use pretty strict way to manage your validators.

## When should I start to use it?

I suggest you to use **FluentValidation.Configuration** when you plan to create project with a lot of validators and you need a convenient way to manage all of them.

If you have your custom logic for validators management **FluentValidation.Configuration** could be as option to simplify your own project by delegating validation management to this library.

## Why just not to use DI library such as Ninject?

It's an option to use DI library such as **Ninject** for registration of your validators. However it will be focused only on bind and resolve of validator types (because this is the main idea of DI libraries and it's fine).

From other hand **FluentValidation.Configuration** is oriented on type you want to validate. It's also provide additional functionality that related to configuration of validators such as dynamic validator setup (described in chapter [Validation Configuration] (https://github.com/mishani0x0ef/FluentValidation.Configuration/wiki/Validation_Configuration)). As you understand DI library cannot cover such specific functions.

## Does this library have support of Jeremy Skinner?

No. Jeremy Skinner (an author of [FluentValidation] (https://github.com/JeremySkinner/FluentValidation)) doesn't have relation to this project. Probably he even doesn't know about it's existance.)

This library was created to cover some functionality that doesn't exist in other [libs related to FluentValidation] (https://github.com/search?utf8=%E2%9C%93&q=FluentValidation). However I will be glad to hear your suggestions and advice about improvements or receive pull request.

Have a good code!