A flow project file describes nodes and their connections. 
It is used to generate a cargo project of that particular flow which is then compiled for a specific target architecture.

# Fields

The flow project format uses JSON syntax and contains the following elements: 


Flow Project: 
- **name**: The flow project's name (type: String).
- **version**: The flow project's version (type: String, format: semantic versioning).
- **packages**: The packages that should be used (nodes and types). Packages reflect the structure of corresponding Rust packages (type: list of Package objects). 
- **flow**: The description of the flow (nodes and their connections) that is executed in this package.
  
Package: 
- **name**: The package's name (type: String).
- **version**: The package version to use (type: String, format: semantic versioning).
- **path**: Optional path to the package (which is essentially the path to the reflected Rust package).

Flow:
- **nodes**: The flow's nodes (type: Dictionary of Node objects (key: node name, value: Node object), Node is the Rust trait which is implemented by all nodes).
- **connections**: Connections between node in- and outputs (type: list of Connection objects).
- **data**: Attached JSON data that is used during node creation for objects that are created using JSON deserialization constructors (type: Dictionary (key: object name, value: object specific JSON)).

Node: 
- **node_type**: Full name of a node (type: String, format: Rust full type names)
- **type_parameters**: Node type parameters and corresponding type choice (type: Dictionary (key: type parameter name, value: type choice as String, format: Rust full type names)).
- **constructor**: The constructor that should be used for object (node) construction (type: String). Available constructors are described in the corresponding package.

Connection: 
- **from_node**: Name of the node with the output edge to connect (type: String).
- **from_output**: Name of the output edge (type: String).
- **to_node**: Name of the node with the input edge to connect (type: String).
- **to_input**: Name of the input edge (type: String).


# Example

```
{
  "name": "flow_project_86",
  "version": "1.0.0",
  "packages": [
    {"name": "flowrs", "version": "1.0.0", "path": "../../../flowrs"}, 
    {"name": "flowrs-std", "version": "1.0.0", "path": "../../../flowrs-std"}
    ],
  "flow":{        
        "nodes": {
            "debug_node": {
                "node_type": "flowrs_std::nodes::debug::DebugNode",
                "type_parameters": {"I": "i32"},
                "constructor": "New"

            },
            "timer_config_node": {
                "node_type": "flowrs_std::nodes::value::ValueNode",
                "type_parameters": {"I": "flowrs_std::nodes::timer::TimerNodeConfig"},
                "constructor": "New"

            },
            "timer_token_node": {
                "node_type": "flowrs_std::nodes::value::ValueNode",
                "type_parameters": {"I": "i32"},
                "constructor": "New"

            },
             "timer_node": {
                "node_type": "flowrs_std::nodes::timer::TimerNode",
                "type_parameters": {"T": "flowrs_std::nodes::timer::SelectedTimer", "U": "i32"},
                "constructor": "New"
            }
        },
        "connections": [
            {
                "from_node": "timer_config_node",
                "from_output": "output",
                "to_node": "timer_node",
                "to_input": "config_input"
            },
            {
                "from_node": "timer_token_node",
                "from_output": "output",
                "to_node": "timer_node",
                "to_input": "token_input"
            },
            {
                "from_node": "timer_node",
                "from_output": "token_output",
                "to_node": "debug_node",
                "to_input": "input"
            }
        ], 
        "data" : {
            "timer_config_node": {
                "value": {"duration": {"secs": 1, "nanos": 0}}
            },
             "timer_token_node": {
                "value": 42
            }
        }
    }
}
```