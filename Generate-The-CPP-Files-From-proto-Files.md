1. Go to the directory where the proto files are present. 
1. In our case ```$cd hbase-protocol/src/main/protobuf``` from project directory
1. Now run the Gen commands as ```protoc --cpp_out=../../../../hbase-native-client/rpc/generated/. *.proto``` I am putting the generated files in hbase-native-client/rpc/generated/ folder