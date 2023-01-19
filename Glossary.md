## Recipe
A *recipe* contains the build information for individual *components* and information that is used in all builds via a special `build` component.

Note that all the directories which are defined for all components are paths relative to the project root, i.e., where the recipe is located.

Options for the special `build` component:
* the C compiler -- everything will be compiled and liked using the specified compiler. Currently, only MSVC and Clang are supported.
* the main source directory -- components' source is contained within their respective subdirectories of this directory.
* the output directory -- final shared objects and executables end up here.
* the object output directory -- compiled object files end up here.

Options for a regular component:
* library/executable name
* source subdirectory name
* libraries to link against
* arguments to pass to the linker

Options for both the special `build` component and any regular component:
* language-specific information -- e.g., the C/C++ standard
* included directories -- directory names to be included in builds.

## Component
A *component* is a *shared object* or *executable* that is built from a specific subdirectory of the main source directory.
