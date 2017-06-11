### protected members

`this.$protected` gives access to the protected namespace of the class hierarchy.

Protected namespace is shared across all classes in the derivation hierarchy.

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

### private members

`this.$private(class)` gives access to the private/isolated namespace of the class.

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

### sealed classes

A sealed class cannot be extended. Any attempt to extend such a class will throw an error during the construction.

```js
class Parent extends AccessSpecifier {
    constructor() {
        super();
        this.sealClass(Parent); // prevent any derivation from this class
    }
}

class Child extends Parent {
    constructor() {
        super(); // will throw TypeError: Class 'Parent' is non-extendable!'
    }
}
```

### properties

Properties exposed by class `AccessSpecifier`:

* `className` - name of the bottom-level class in the derivation hierarchy
* `isAbstract` - set `true` when creating `AccessSpecifier` directly, as `new AccessSpecifier()`, rather than through inheritance.
