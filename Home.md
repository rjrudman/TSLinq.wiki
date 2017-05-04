TSLinq is an ES5 compatible port of .NET's LINQ library which tries to be as true to the original as possible.

TSLinq utilises lazily evaluated Enumerable<T>'s, rather than eager evaluation found in other libraries. In addition, it supports ES6 generators allowing for powerful data manipulation.

Ships with a fully functional implementation of Dictionary<TKey, TValue>() which supports collision handling, proper identity hashing by default and custom equality comparers.