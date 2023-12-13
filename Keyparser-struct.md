### About Keypaser source struct

All classes, types, function of __Keyparser__ are containing in namespace _keypaser_.

There are all types and classes of __Keyparser__:

    namespace keyparser {
        typedef vector<string> Args;
        typedef vector<pair<Key, Task>> TaskTree;

        class `[Key](https://github.com/dyukoffv4/KeyParser/wiki/Key-module)`;
        class [Parser](https://github.com/dyukoffv4/KeyParser/wiki/Parser-module);
        class [Task](https://github.com/dyukoffv4/KeyParser/wiki/Task-module);
    }

_vector, string, pair and e.g. are STL containers._

For __Keyparser__ to work, you need to have the following libraries available: `<iostream>, <string>, <vector>`.

Types _Args_ and _TaskTree_ not intended for users and used in internal __Keyparser__ processes.
Class _Task_ has unfinished functionality and will change as new modules and classes are added. More about it here.

Learn more about modules: [Key](https://github.com/dyukoffv4/KeyParser/wiki/Key-module), 
[Parser](https://github.com/dyukoffv4/KeyParser/wiki/Parser-module), [Task](https://github.com/dyukoffv4/KeyParser/wiki/Task-module).