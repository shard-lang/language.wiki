
# Source module

Module in plain text file in source format. This modules are accessible via directory structure.

# Binary module

Compiled module which benefits from faster loading. In fact it can contain multiple source-like modules - it can be a library. A directory of multiple source modules can be packed into one binary module or multiple separate binary modules.

The basic block in binary module represents a single source module and single binary module can contain multiple basic blocks. Each block have module name which can be used in module lookup. Each block can contain multiple subblocks but at least one must be present. A subblock represents single source module in specific storage format. Format can be for example source code, serialized AST, LLVM IR or native code. The language doesn't restrict supported formats. The module user just extract the best block according to format.

## Structure

**Work In Progress**

# Module lookup

When user specifies `use` statement with required module the Shard must be able to find required module. First it try to find required module in global repository (system and user) and if fails it try to find it in local repository (current directory).

1. Extract the first part of module path.
2. Try to find binary module with that name. If found, open binary module and perform internal lookup (see binary module specification).
3. Try to open directory with that name. If found, goto 1.
4. Fail to find module.
