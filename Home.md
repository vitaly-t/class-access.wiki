## Accessing protected members

```js
class ClassA extends AccessSpecifier {
    constructor() {
        super();
        let a = this.$protected; // access protected namespace
        a.msg = 'Hello World!';
    }
}

class ClassB extends ClassA {
    constructor() {
        super();
        let a = this.$protected; // access protected namespace
        a.msg = 'New Message'; // overrides what ClassA set
    }
}
```

## Accessing private members

```js
class ClassA extends AccessSpecifier {
    constructor() {
        super();
        let p = this.$private(ClassA); // access private namespace of the ClassA
        p.msg = 'Hello World!'; // isolated value of the class
    }
}

class ClassB extends ClassA {
    constructor() {
        super();
        let p = this.$private(ClassB); // access private namespace of the ClassB
        p.msg = 'New Message'; // isolated value of the class
    }
}
```
