SDK for the public peers API.

## Get peers list

Gets list of peers from provided filter parameters.

    risesdk.api.peers.getList(state: <state>, os: "<os>", version: "<version>", limit: <limit>, offset: <offset>, orderBy: "<field>")

* state: State of peer. 1 - disconnected. 2 - connected. 0 - banned.
* os: OS of peer.
* version: Version of peer.
* limit: Limit to show. Max limit is 100.
* offset: Offset to load.
* orderBy: Name of column to order. After column name must go "desc" or "acs" to choose order type.

All parameters are optional and joined by "OR".

## Get peer

    risesdk.api.peers.get("<ip>", <port>)

## Get peer version and build time

    risesdk.api.peers.version()
