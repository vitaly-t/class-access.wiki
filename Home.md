## Accessing protected members

```js
class ClassA extends AccessSpecifier {
    constructor() {
        super();
        var shared = this.$protected; // access protected derivation space
        shared.msg = 'Hello World!';
        shared.value1 = 123;
    }
}

class ClassB extends ClassA {
    constructor() {
        super();
        var shared = this.$protected; // access protected derivation space
        shared.msg = 'New Message'; // overrides what ClassA set
        shared.value2 = 456;
    }
}
```