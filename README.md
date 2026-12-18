# Fint-elev-dummy-adapter

## To run locally:
1. Get an adapter from customer-portal
2. Set up the credentials in environment variables in the project

## Testing with fint-core-bridge

To send core1 stuff to fint-core-bridge, run application with "local" profile enabled.

You also need to set the following environment variables:

```
FINT_ADAPTER_CLIENT_ID=changeme
FINT_ADAPTER_CLIENT_SECRET=changeme
FINT_ADAPTER_ORGANIZATIONS=novari.no
FINT_ADAPTER_PASSWORD=changeme
FINT_ADAPTER_USERNAME=changeme
```

Here is one you can paste in the field in intellij:

```
FINT_ADAPTER_CLIENT_ID=changeme;FINT_ADAPTER_CLIENT_SECRET=changeme;FINT_ADAPTER_ORGANIZATIONS=novari.no;FINT_ADAPTER_PASSWORD=changeme;FINT_ADAPTER_USERNAME=changeme
```