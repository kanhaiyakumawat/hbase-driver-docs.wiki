# Building gRPC 
Building gRPC should have been as simple as its mentioned in the link [here](https://github.com/grpc/grpc/blob/release-0_11/INSTALL) But there is a bug in the code and we have to modify the code slightly. So follow these steps:

## Clone the gRPC Repo and update repo
```
 $ git clone https://github.com/grpc/grpc.git
 $ cd grpc
 $ git submodule update --init
```
## Then modify the code as:
```
diff --git a/src/compiler/csharp_generator.cc b/src/compiler/csharp_generator.cc
index 7b497df..5a8746d 100644
--- a/src/compiler/csharp_generator.cc
+++ b/src/compiler/csharp_generator.cc
@@ -44,7 +44,7 @@
 
 using google::protobuf::compiler::csharp::GetFileNamespace;
 using google::protobuf::compiler::csharp::GetClassName;
-using google::protobuf::compiler::csharp::GetUmbrellaClassName;
+using google::protobuf::compiler::csharp::GetReflectionClassName;
 using grpc::protobuf::FileDescriptor;
 using grpc::protobuf::Descriptor;
 using grpc::protobuf::ServiceDescriptor;
@@ -234,7 +234,7 @@ void GenerateServiceDescriptorProperty(Printer* out, const ServiceDescriptor *se
   out->Print("public static global::Google.Protobuf.Reflection.ServiceDescriptor Descriptor\n");
   out->Print("{\n");
   out->Print("  get { return $umbrella$.Descriptor.Services[$index$]; }\n",
-             "umbrella", GetUmbrellaClassName(service->file()), "index",
+             "umbrella", GetReflectionClassName(service->file()), "index",
              index.str());
   out->Print("}\n");
   out->Print("\n");
```
## Build the code and install it
```
$ make 
 $ [sudo] make install
```
## Install dependencies 
```
$ [sudo] apt-get install build-essential autoconf libtool
```

That should do!!