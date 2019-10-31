## An intro
Using Preact as a framework has benefitted my development as a Front-end Developer. I worked with frameworks in the past (Vue, Svelte, a bit of React and Nuxt (Vue but SSR)) so I already knew what the concept of a framework was and since I've worked with React in the past I knew the basics of the syntax of Preact, because it's based on React.

## What is Preact?
Preact presents itself as an React alternative. I put out two of the main differences in this wiki from the Preact website:

### Closer to the DOM
> Preact provides the thinnest possible Virtual DOM abstraction on top of the DOM. It builds on stable platform features, registers real event handlers and plays niceliy with other libraries. Preact can be used directly in the browser without any transpilation steps.
[Source](https://preactjs.com/)

Like the quote above describes Preact is closer to the DOM than React. Whereas React registers it's own eventhandlers like `onChange`, Preacts binds to the DOM event `onInput`.

### Small Size
> Most UI frameworks are large enough to be the majority of an app's JavaScript size. Preact is different: it's small enough that your code is the largest part of your application. That means less JavaScript to download, parse and execute - leaving more time for your code, so you can build an experience you define without fighting to keep a framework under control.
[Source](https://preactjs.com/)

I found an article that underlines the above quote: [See the article](https://medium.com/dailyjs/javascript-framework-battle-hello-world-in-each-cli-cfdba8bf5e4b). In this article we can see that Preact's bundle size is only 9.29KB for a Hello World example, whereas React's bundle size is about 5 times larger with 47.73KB. This means that the browser has to parse far less JavaScript on initial page load which makes my Preact app faster a similar React app!

## Why Preact?
When the course started I was assigned to the 'wild west group' which meant that I was restricted to any framework as long if it's not React, Angular, Svelte, Ember or Vue.

I therefore did some research on JavaScript frameworks ([project log]()) and decided that Preact fits the bill.

Since I care a lot about performance and small bundle sizes I wanted to use a framework that has a small bundle size and that's fast and lightweight. But, I also wanted to learn some things about React and it's syntax, but I couldn't use it due to course restrictions so...

## Differences to React
Although Preact and React share the same syntax and component structure there are some differences, the positives and negatives of the differences are stated below.

### Negatives
With React you can write all your components, statefull or stateless, in a functional way by using a useState hook if you need a stateful functional component.

In the stable version of Preact I used (v8.x) you unfortunately can't do this yet. Hooks are shipped with Preact v10.x but I did not want to leave my stable version, fearing something would break in the process.

Not using hooks was a bit of a bummer for me since I think it makes your components look a lot cleaner and simpler.

### Positives
On the other hand, Preact also has some handy dandy things that are different to React, one of those things is that I can use `class="my-awesome-class"` as an attribute to my rendered elements instead of `className="my-awesome-class"`.

Also, Preact makes it possible to destructure state and props from the render method:

```jsx
// React
class MyClass extends Component {
    render() {
        const { firstName } = this.state
        const { lastName } = this.props
        
        return (
            <p>{`${firstName} ${lastName}`}</p>
        )
    }
}

// Preact awesomeness
class MyClass extends Component {
    
    render({ lastName }, { firstName }) {
        return (
            <p>{`${firstName} ${lastName}`}</p>
        )
    }
}
```

This makes my code look simpler in a way that it's a bit more readable, although there is some magic happening which you don't know if you're not into Preact.

## Reflection on using Preact
I found using Preact very intiutive, for almost every problem I could refer to the React docs since it's practically the same syntax. Although using it was very intiutive I am a bit disappointed by the Preact community. Libraries are mostly built by one person and one person only. Issues therefore don't get fixed very often (hence I had to revert back to v2.0.3 of `preact-redux`) and some things, like using class components in v8.x look a bit outdated.

The core framework is very easy to use and get's updated pretty frequently. However, as stated earlier, the libraries like `preact-redux` and `preact-router` look a bit unstable at times. I therefore wouldn't use Preact for a really big production app. However, if your project is small and you need to get something up and running and care about runtime performance Preact would be the way to go for me.