# Generic Binary Search Tree

A small C# console project implementing a generic search tree for values that implement IComparable<T>.

## Current operations

- Insert values
- Search for a value
- Traverse the tree in preorder

The console sample prints the tree and asks for a value to search.

## Run

Install a compatible .NET SDK, then from the repository root:

```bash
dotnet build BinaryTree.sln
dotnet run --project BinaryTree/BinaryTree.csproj
```

The implementation is an educational binary search tree. It does not currently provide balancing guarantees, so lookup and insertion can become linear for an unbalanced input sequence.