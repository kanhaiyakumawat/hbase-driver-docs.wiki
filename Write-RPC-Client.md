# Overview
So now we have RPC client/server files generated using the gRPC pluging. We have also generated the cpp/header files from using protoc. Its time to write a Makefile and write the client.
# Write a Makefile
```bash
CXX = g++
CPPFLAGS += -I/usr/local/include -pthread
CXXFLAGS += -std=c++11
LDFLAGS += -L/usr/local/lib -lgrpc++_unsecure -lgrpc -lgpr -lprotobuf -lpthread -ldl
PROTOC = protoc
GRPC_CPP_PLUGIN = grpc_cpp_plugin
GRPC_CPP_PLUGIN_PATH ?= `which $(GRPC_CPP_PLUGIN)`

PROTOS_PATH = ../../protos

vpath %.proto $(PROTOS_PATH)

all: system-check rpc_client greeter_server greeter_async_client greeter_async_server

rpc_client: Client.pb.o Client.grpc.pb.o rpc_client.o AccessControl.pb.o ClusterId.pb.o FS.pb.o MasterProcedure.pb.o RowProcessor.pb.o WAL.pb.o Admin.pb.o ClusterStatus.pb.o HBase.pb.o MultiRowMutation.pb.o RPC.pb.o ZooKeeper.pb.o Aggregate.pb.o Comparator.pb.o HFile.pb.o Procedure.pb.o SecureBulkLoad.pb.o Authentication.pb.o Encryption.pb.o LoadBalancer.pb.o Quota.pb.o Snapshot.pb.o Cell.pb.o ErrorHandling.pb.o MapReduce.pb.o RegionNormalizer.pb.o Tracing.pb.o Client.pb.o Filter.pb.o Master.pb.o RegionServerStatus.pb.o VisibilityLabels.pb.o
        $(CXX) $^ $(LDFLAGS) -o $@
clean:
        rm -f *.o *.pb.cc *.pb.h rpc_client greeter_server greeter_async_client greeter_async_server


# The following is to test your system and ensure a smoother experience.
# They are by no means necessary to actually compile a grpc-enabled software.

PROTOC_CMD = which $(PROTOC)
PROTOC_CHECK_CMD = $(PROTOC) --version | grep -q libprotoc.3
PLUGIN_CHECK_CMD = which $(GRPC_CPP_PLUGIN)
HAS_PROTOC = $(shell $(PROTOC_CMD) > /dev/null && echo true || echo false)
ifeq ($(HAS_PROTOC),true)
HAS_VALID_PROTOC = $(shell $(PROTOC_CHECK_CMD) 2> /dev/null && echo true || echo false)
endif
HAS_PLUGIN = $(shell $(PLUGIN_CHECK_CMD) > /dev/null && echo true || echo false)

SYSTEM_OK = false
ifeq ($(HAS_VALID_PROTOC),true)
ifeq ($(HAS_PLUGIN),true)
SYSTEM_OK = true
endif
endif

system-check:
ifneq ($(HAS_VALID_PROTOC),true)
        @echo " DEPENDENCY ERROR"
        @echo
        @echo "You don't have protoc 3.0.0 installed in your path."
        @echo "Please install Google protocol buffers 3.0.0 and its compiler."
        @echo "You can find it here:"
        @echo
        @echo "   https://github.com/google/protobuf/releases/tag/v3.0.0-alpha-1"
        @echo
        @echo "Here is what I get when trying to evaluate your version of protoc:"
        @echo
        -$(PROTOC) --version
        @echo
        @echo
endif
ifneq ($(HAS_PLUGIN),true)
        @echo " DEPENDENCY ERROR"
        @echo
        @echo "You don't have the grpc c++ protobuf plugin installed in your path."
        @echo "Please install grpc. You can find it here:"
        @echo
        @echo "   https://github.com/grpc/grpc"
        @echo
        @echo "Here is what I get when trying to detect if you have the plugin:"
        @echo
        -which $(GRPC_CPP_PLUGIN)
        @echo
        @echo
endif
ifneq ($(SYSTEM_OK),true)
        @false
endif

```

# Write a client 
```cpp
#include <iostream>
#include <memory>
#include <string>

#include <grpc++/grpc++.h>

#include "Client.grpc.pb.h"
using namespace hbase;
using namespace hbase::pb;
using grpc::Channel;
using grpc::ClientContext;
using grpc::Status;
using hbase::pb::GetRequest;
using hbase::pb::GetResponse;
using hbase::pb::ClientService;


class RPCClient {
 public:
  RPCClient(std::shared_ptr<Channel> channel)
      : stub_(ClientService::NewStub(channel)) {}

  // Assambles the client's payload, sends it and presents the response back
  // from the server.
  std::string Get(const std::string& user) {
    // Data we are sending to the server.
    GetRequest request;

    // Container for the data we expect from the server.
    GetResponse reply;

    // Context for the client. It could be used to convey extra information to
    // the server and/or tweak certain RPC behaviors.
    ClientContext context;
    //RegionSpecifier *region_sp = new RegionSpecifier();
    //->set
    // The actual RPC.
    Status status = stub_->Get(&context, request, &reply);

    // Act upon its status.
    if (status.ok()) {
      return "success";
    } else {
      return "RPC failed";
    }
  }

 private:
  std::unique_ptr<ClientService::Stub> stub_;
};

int main(int argc, char** argv) {
  // Instantiate the client. It requires a channel, out of which the actual RPCs
  // are created. This channel models a connection to an endpoint (in this case,
  // localhost at port 50051). We indicate that the channel isn't authenticated
  // (use of InsecureChannelCredentials()).
  RPCClient greeter(grpc::CreateChannel(
      "localhost:16010", grpc::InsecureChannelCredentials()));
  std::string user("world");
  std::string reply = greeter.Get(user);
  std::cout << "RPC received: " << reply << std::endl;

  return 0;
}
```
# Build the client
```bash
$ make
```