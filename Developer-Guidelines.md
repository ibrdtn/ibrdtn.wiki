## IBR-DTN Eclipse formatter
You can download an eclipse formatter, which (approximately) represents the coding style of IBR-DTN:

[eclipse_formatter_ibr_dtn.xml](https://raw.githubusercontent.com/ibrdtn/ibrdtn/master/docs/eclipse_formatter_ibr_dtn.xml)

## Coding guidelines

When submitting code to IBR-DTN please follow the recommended patterns listed below.


### C++ standard library with its containers and iterators

The IBR-DTN project started way before the C++11 standard has been passed. The goal was to run on embedded devices. In the past, code for those was often compiled with proprietary compilers with do not support the latest and greatest feature-set. For that reason, we still stick to the [C++03 standard](https://en.wikipedia.org/wiki/C%2B%2B03) although there exists very nice features in the newer standards.

If possible use the C++ containers, iterators, and algorithms rather than external libraries. C++ has a great library of standard components. A good reference is available here: http://en.cppreference.com/w/cpp/language

Since some of you requested to contribute code with features of C++11 or above, I started to think about a path of migration. In general, it is ok for me to add isolated features based on C++11 and above as long as it is possible to disable the code using configure options. This guarantees that the base of IBR-DTN is still functional on old devices. A contribution of code changes within legacy code, this approach is not an option.

To migrate IBR-DTN completely, someone has to review and rethink about the ibrcommon abstraction layer. Some classes in there can be replaced by built-in features of C++11 (e.g. threads and mutexes). But this is an elaborate project and certainly needs time. If someone starts with it (even partially), a new branch will be necessary until it is finished.


### References over pointers

If possible use references instead of pointers. Pointers are hard to maintain and often lead to memory leaks. If you use instances, copies, and references this is almost impossible. However, sometimes it is necessary to use pointers for optimizations. In this case, use the thread-safe refcnt_ptr template available in ibrcommon.

```
refcnt_ptr<std::string*> s(new std::string());
```

### Use templates, if reasonable

Templates are fabulous. But use them with care! They does not make any sense if they if they are only used once. If used too much, templates make debugging a nightmare.


### Exceptions, yes please!

Yes, we use exceptions. I know that many developer hate them. But if you embrace the strength of this paradigm, they can be really helpful and make code much more safe. If you use exceptions, keep in mind that the execution might jump out of your code and might skip some important routines (e.g. memory freeing). However, if you follow the reference-over-pointers guideline, you will get less in trouble.


