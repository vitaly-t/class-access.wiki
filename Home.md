## Accessing protected members

```js
class Parent extends AccessSpecifier {
    constructor() {
        super();
        let a = this.$protected; // access protected namespace
        a.msg = 'Hello World!';
    }
}

class Child extends ClassA {
    constructor() {
        super();
        let a = this.$protected; // access protected namespace
        a.msg = 'New Message'; // override what class Parent set
    }
}
```

## Accessing private members

```js
class Parent extends AccessSpecifier {
    constructor() {
        super();
        let p = this.$private(Parent); // access private namespace of class Parent
        p.msg = 'Hello World!'; // isolated value of the class
    }
}

class Child extends Parent {
    constructor() {
        super();
        let p = this.$private(Child); // access private namespace of class Child
        p.msg = 'New Message'; // isolated value of the class
    }
}
```

## Sealed classes

```js
class ClassA extends AccessSpecifier {
    constructor() {
        super();
        this.sealClass(ClassA); // prevent any derivation
    }
}
```