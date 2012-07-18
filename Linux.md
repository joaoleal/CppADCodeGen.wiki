There are some useful classes to automatically generate, compile and link a dynamic library in Linux.

```C++
#include <iosfwd>
#include <vector>
#include <cppad_cgoo/cg.hpp>

using namespace CppAD;

int main(void) {
    // use a special object for source code generation
    typedef CG<double> CGD;
    typedef AD<CGD> ADCG;

    // independent variable vector
    std::vector<ADCG> U(2);
    Independent(U);

    // dependent variable vector 
    std::vector<ADCG> Z(1);

    // the model
    ADCG a = U[0] / 1. + U[1] * U[1];
    Z[0] = a / 2;

    ADFun<CGD> fun(U, Z);

    /**
     * Create the dynamic library
     * (generates and compiles source code)
     */
    CLangCompileModelHelper<double> compModelH(&fun, "model");
    compModelH.setCreateJacobian(true);

    CLangCompileDynamicHelper<double> compDynH(&compModelH);
    
    GccCompiler<double> compiler;
    DynamicLib<double>* dynamicLib = compDynH.createDynamicLibrary(compiler);

    /**
     * Use the dynamic library
     */
    DynamicLibModel<double>* model = dynamicLib->model("model");
    std::vector<double> x(U.size());
    x[0] = 2.5;
    x[1] = 3.5;
    std::vector<double> jac = model->Jacobian(x);

    // print out the result
    std::cout << jac[0] << " " << jac[1] << std::endl;

    delete model;
    delete dynamicLib;
}
```