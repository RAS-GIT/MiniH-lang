# MiniH-lang

MiniH lang specification (Mini Haxe) .mh files
MiniH - minimalistic general purpose object oriented programming language with HAXE-like syntax.
Core features:
1) Explicit types for pointers
2) Deterministic OOP
3) No gc
4) Translation to C99
5) MIT license

При выходе из main функции включается анализатор, собирает
все утекшие объекты и показывает их, количество ссылок и номер
строчки в которой был объявлен объект.

# library import
# import module/submodule as modulename;

# variable definition
# mod var a : Type = x;
# mod const a : Type = x;
{public var count : i64 = 2;}
{private var max_count : i64 = 40;}

# function definition
# mod func name(a : Type = val, b : Type) : Type {}

# library namespace 
# module.submodule.func();
# modulename.func();

# pointer workflow
#
# var a : i64 = 5;
# var aptr : i64ptr;
# aptr.store(a);
# possible in one line (syntax shugar):
# var aptr : i64ptr = store(a);
#
# value workflow
#
# aptr.real = value; // store value into variable by pointer
# aptr.real(value); // function-like form (syntax shugar)
# aptr.real += value;
#
# var b : i64 = aptr.real + 5; // get value by pointer
# aptr.real + 5; // doing nothing
#
# var rawaddr : i64 = aptr.raw; // get raw adress from pointer type
# var cptr : i64ptr;
# cptr.storeraw(rawaddr); // make pointer duplicate
# possible in one line (syntax shugar):
# var cptr : i64ptr = storeraw(rawaddr);
#
# struct workflow with pointers
# structptr.real.field; // no exceptions for syntax shugar

# control flow
# if (bool) {}
# elif (bool) {}
# else {}

# loops
# for i in (n) {} // pure counting
# for i in (min, max) {}
# for i in (start, end, step) {} // for non increment loops
# for i in list {} // syntax shugar for oop extension
# tutorial
# for i in (5) {} '0, 1, 2, 3, 4'
# for i in (3, 7) {} '3, 4, 5, 6'
# for i in (0, 5, 1) {} '0, 1, 2, 3, 4'
# for i in (10, 0, -2) {} '10, 8, 6, 4, 2'
#
# while (bool) {}

# object workflow without gc
# var objdum : ObjectDum = new Object; // manual object creation always return object dummies
# 'yourname'Dum form like pointers 'yourname'ptr
#
# objects can work with pointers, but not recomended
# objdum.raw; // get raw adress
# var optr : ObjectPtr = storeraw(objdum.raw); // exception in underscore ptr naming for syntax shugar
#
# var obj : Object = objdum.get(); // return real object and increment reference counting
# var obj1 : Object = obj; // ERROR : objects cant be assigned, call ObjectDum.get() for correct ref counting
# 'return Object;' or 'return ObjectVar;' or 'return obj;' not allowed
# function call like 'func(Object);' not allowed, use 'func(ObjectDum);' instead
# 'obj = null;' not allowed
# 'var obj : Object = null;' not allowed
# 'var obj : Object = ObjectDum.get(); obj = ObjectDum2.get();' not allowed
# 'var obj : Object; obj = ObjectDum.get();' not allowed
# 'var obj : Object;' allowed only inside class fields
# 'var obj : Object = ObjectDum.get();' allowed
#
# obj.field;
# obj.func(); // default object flow
# obj.release(); // decrement reference counting and clear object when count = 0
# 
# std.print(obj); // print 'null', compiler automatically do objvar = null; when call release() for this variable
#
# 'std.print(objdum.get());' ERROR: ObjectDum.get() allowed only inside this syntax - 'var obj : Object = ObjectDum.get();'
# 'var obj : Object = objdum.get(); std.print(obj);' // print 'null' because in last step count = 0, object cleared
# also call ObjectDum.get() allowed only on this syntax 'var obj : Object = ObjectDum.get();'
# because you cant release object when call just 'objdum.get();' in vacuum
# also allowed 'this.field = objdum.get();' only in new() section
# 'this.field = objdum.get(); this.field = objdum1.get();' not allowed in new section
# 'this.field = objdum.get(); this.field = objdum.get();' not allowed in new section
