# Coding Standard


## General

* Max Col length of 80-100.
* 1 statement per line.
* Code blocks seperated by {}.
* Capital for method/function names.
* Camel case for variable names.
* Single character names for temp variables only.
* Indent of 4 spaces

Example:

    int Main() {
        int i = 0;
        do {
            Console.WriteLine(i);
            i = i + 1;
        } while(i < 60);
    }

## Commenting

Summary followed by inline following XML format.

Example:

    <sum>....</sum>
    ....
    //....


## Overall Example

    <sum>Writes 1-59 to console</sum>
    <rem>No remarks</rem>
    public void Counter() {
        int i = 0;
        do {
            Console.WriteLine(i);
            i = i + 1;
            // increment i
        } while(i < 60);
    }

