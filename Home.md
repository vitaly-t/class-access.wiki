## Accessing protected members

```js
class ClassA extends AccessSpecifier {
    constructor() {
        super();
        var shared = this.$protected; // access protected derivation space
        shared.msg = 'Hello World!';
    }
}

class ClassB extends ClassA {
    constructor() {
        super();
        var shared = this.$protected; // access protected derivation space
        shared.msg = 'New Message'; // overrides what ClassA set
    }
}
```