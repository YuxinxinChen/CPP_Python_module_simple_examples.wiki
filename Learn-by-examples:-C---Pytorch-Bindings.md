### Example link: 
https://github.com/YuxinxinChen/CPP_Python_module_simple_examples

### Contents:
- Folder pybind\_hello\_module: example of using pybind11 to bind a c++ module
- Folder torch\_custom_ops: example of registering c++ custom operators with PyTorch
- Folder torch\_hello\_module: example of registering c++ module with PyTorch (using an operator registration way)
- Folder torch\_tensorlist\_module: Some APIs are only defined in PyTorch binding APIs such as TensorList. Therefore, the c++/cuda modules should be registered using both pybind11 and PyTorch bindings.
- Folder python\_cuda\_module: example of calling cuda kernels
