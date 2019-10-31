Since I am part of the 'wild west' group I had to come up with a framework myself. So I decided to do some research. At first I defined some criteria on which the frameworks should do good, as follows:
1. The framework needs to have a small bundle size, preferably < 10KB gzipped from the start
2. State management of the framework shouldn't be a hassle
3. Performance of a live application should be 💯

## Stencil JS ⛔️
Stencil is a compiler for web components. This means that's not really a framework and also not intended to use it like it is a framework. Although it would be a nice challenge to use Stencil as a framework I decided not to do that in the coming weeks, maybe some other time.

## Riot JS ⛔️
Riot is a small framework but has no big community so the only docs I can mostly rely on is the docs of Riot itself. Also there are sounds that state management in Riot is not all that nice so this is also a no go for me.

## Preact ✅
Preact is a very small React alternative. It uses the same syntax as React but is somewhat behind. For example, if you need state you have to write a `class` component while with React you can use something like `useState` and still write functional components. Since I want to do something with React in this course and since I really care about bundle size I decided to go with Preact as my framework.