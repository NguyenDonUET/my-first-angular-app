Outline: 12

## Intro

- the foundational building blocks for any Angular application
  TypeScript class
  HTML template
  CSS styles
- Angular CLI finds a tag that is not a known HTML element, such as <app-root>, it starts searching components. how does it know where to start? main.ts

appConfig:

- providers: define services đc dùng trong entire app
- routing services: route configuration

👉 Angular template syntax

- extend and enrich the standard HTML syntax
- interpolation `<h1>Hello, {{ title }}</h1>`

👉 Angular DevTools

- go to TypeScript file of the current component: <>
- db click component will go to HTML DOM

👉 VSCode Debugger

- add breakpoints
- Run and debug

👉 EditorConfig

- .editorconfig để override configs such as indentation or spacing của VSCode editor settings ở user/project level
- To ensure the consistency of the coding style across
  your team.

> unable to launch browser: unable find install of browsers on system -> change browser type pwa-msedge

> instructs(v)

- "comprises" = bao gồm / cấu thành nên
  comprises a tree of components.

## Structuring User Interfaces with Components

• Creating our first component

- component control different web page parts called views
- structure of an Angular component

* `@Component` is an Angular decorator that defines the properties of component, decorator là method nhận vào object là metadata để config
* dưới v16 ko cần imports trong `@Component`, từ v16 có standalone property
  sẽ có import, v19 trở lên standalone là default

- create component with Angular CLI: ng generate component product-list

• Interacting with the template

- import/load a component: thêm vào imports, add its
  selector inside an HTML template
- Displaying data from the component class

* dùng {{}}
* property binding <h1 [innerText]="title"></h1>

- Controlling data representation
  `ng generate interface product`

* @if, @else if
* Iterating through data: @empty
  @for (product of products; track product.id; let variable=property) {}

VD: @for (product of products; track product.id; let i = $index) {

- @switch, @case

* Styling

- Class binding:

```html
<p [class.star]="isLiked"></p>
<p current={
 star: true,
 active: false
}></p>
```

- Style binding: <p [style]="currentStyles"></p>

* Getting data from the template
  (click)="selectedProduct = product"

> older version: \*ngIf

• Component inter-communication
👉 Passing data using an input binding ~ props

- The input function is part of the Signals API and is used when we want to pass data from
  one component down to another component.
  `product = input<Product>();`
  // access it: product()
  // parent pass props: `[product]="selectedProduct"` -> input binding
  // required props: `product = input.required<Product>();`
- Listening for events using an output binding ~ props là callback func

```js
  added = output();
  addToCart() {
    this.added.emit();
  }
```

- Emitting data through custom events: gửi data từ con lên cha

```html
<app-product-detail
  [product]="selectedProduct"
  (added)="onAdded($event)"
</app-product-detail>

// product-detail:   this.added.emit(this.product()!);
```

**Local reference variables in templates**

```
<app-product-detail
 #productDetail
  [product]="selectedProduct"
/>
//access it
<span>{{productDetail.product()!.title}}</span>
```

## Encapsulating CSS styling

- shadow DOM: css coped
- We can change it by setting the `encapsulation` property of the @Component decorator
  `encapsulation: ViewEncapsulation.None`

## Deciding on a change detection strategy

- Change detection is the mechanism that Angular uses internally to detect changes that occur
  in component properties and reflect these changes to the view.
- Every component has a change detector
- Angular uses a process called `monkey patching` to modify
  such events by overwriting their default behavior using a library called `Zone�js`.
- Nó sẽ ko tốt cho performance nếu components that render a large amount of data.
- **SOl:** đổi strategy trong changeDetection property of the @Component

> https://angular.dev/best-practices/skipping-subtrees

## Introducing the component lifecycle

• `ngOnInit`: This is called when a component is initialized
• `ngOnDestroy`: This is called when a component is destroyed
• `ngOnChanges`: This is called when values of input binding properties in the component
change
• `ngAfterViewInit`: This is called when Angular initializes the view of the current compo
nent and its child components

# 04 Pipes and Directives

## Manipulating data with pipes

- Pipes transform data into the desired format, and display the output in the template
  `expression | pipe:param`
- import `CommonModule` before using built-in pipes in the component template

`<p>{{ product()!.price | currency : "EUR" }}</p>`
132
