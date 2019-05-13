Our app for ingesting arbitrarily-shaped JSON payloads.

Originally developed to support solarcast (see [v0 plan](https://docs.google.com/presentation/d/1sYXFg_Jk7L_p3lykbDqdX2QgR54AA5ltJ3piTLEOwRQ)).

Now being used in conjunction with pointcast, solarcast nano and other new devices.

Will accept any JSON payload that contains a `device` field (soon to be changed to `device_urn`).

See [infra diagram](https://docs.google.com/presentation/d/18RDRvmfqSg3fvxhU4Aw4yKs_9OdHCTBfR-Ace7KrmpI/edit#slide=id.g325d0a695a_0_43) for information on how it connects to data publishers and storage mechanisms.