# init 
```
kubebuilder init --domain=example.com --repo example.com/memcached
```

# create api 
```
kubebuilder create api --group cache --version v1alpha1 --kind Memcached
```

# generate 
```
make generate
```