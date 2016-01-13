# Generating the Client and Server classes
In our last step we built the gRPC and installed it in our system. Now, we are going to use this protoc-gen-grpc plugin to generate the RPC Client classes. it will generate the Server classes too, but those are of no use for us as we are working for client.

# Generate the grpc classes using
```
$ protoc --grpc_out=../../../../hbase-native-client/rpc/grpc/. --plugin=protoc-gen-grpc=/usr/local/bin/grpc_cpp_plugin *.proto
```
We are running these commands from the directory which has proto files. Choose your path accordingly.

# Generte the cpp/header files
We already learnt in previous steps, how to generate the cpp/header files using protoc.
```
$ protoc --cpp_out=../../../../hbase-native-client/rpc/grpc/. *.proto
```
