# Common Patterns

- **Start from a proven skeleton** when building something new: find a maintained project that solves
  most of the problem and work within its structure (see `development-workflow.md`, "Research & Reuse").
- **Repository pattern**: put data access behind one interface (find, create, update, delete). Business
  logic depends on the interface, not on the storage behind it.
- **API responses** use one envelope: a success indicator, the data (null on error), an error message
  (null on success), and paging metadata where the result is paged.
