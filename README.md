# init 
```
kubebuilder init --domain=example.com --repo example.com/memcached
```

# create api 
```
kubebuilder create api --group cache --version v1alpha1 --kind Memcached
```

# make generate 
```
# create the DeepCopy implementations in api/v1alpha1/zz_generated.deepcopy.go
make generate
```

# make manifests 
```
# make manifests to generate the CRD manifests under config/crd/bases and a sample for it under config/samples
make manifests
```

# Sample of custom resources
```
# edit config/samples/cache_v1alpha1_memcached.yaml to add
spec:
  # TODO(user): Add fields here
  size: 1
```