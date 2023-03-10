## Examples

* Creating a [sparse LU factorization](https://github.com/wo80/CSparse.NET/wiki/Sparse-LU-example)
* Creating a [sparse Cholesky factorization](https://github.com/wo80/CSparse.NET/wiki/Sparse-Cholesky-example)
* Creating a [sparse QR factorization](https://github.com/wo80/CSparse.NET/wiki/Sparse-QR-example)
* Creating a [sparse LDL<sup>T</sup> factorization](https://github.com/wo80/CSparse.NET/wiki/Sparse-LDLt-example)

## Limitations

The number of elements an array can hold on the .NET platform is limited to approximately `2^31`, see [System.Array](https://learn.microsoft.com/en-us/dotnet/api/system.array?view=net-7.0#remarks) and [gcAllowVeryLargeObjects](https://learn.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/runtime/gcallowverylargeobjects-element#remarks) remarks. If you are dealing with very large matrices, a factorization might exceed this limit and you will have to resort to native libraries.