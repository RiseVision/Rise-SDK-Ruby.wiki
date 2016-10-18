Blocks management SDK.

## Get block

Gets block by provided id.

    risesdk.api.blocks.get("<id>")

## Get block list

Gets all blocks by provided filter(s).

    risesdk.api.blocks.getList(totalFee: <totalFee>, totalAmount: <totalAmount>, previousBlock: "<previousBlock>", height: <height>, generatorPublicKey: "<generatorPublicKey>", limit: <limit>, offset: <offset>, orderBy: "<field>")

* totalFee: total fee of block.
* totalAmount: total amount of block.
* previousBlock: previous block of need block.
* height: height of block.
* generatorPublicKey: generator id of block in hex.
* limit: limit of blocks to add to response. Default to 20.
* offset: offset to load blocks.
* orderBy: field name to order by. Format: fieldname:orderType. Example: height:desc, timestamp:asc

All parameters are optional and joined by "OR".

## Get blockchain fee

Get transaction fee for sending "normal" transactions.

    risesdk.api.blocks.getFee()

## Get blockchain fees schedule

Get transaction fee for all types of transactions.

    risesdk.api.blocks.getFeesSchedule()

## Get blockchain reward schedule

Gets the forging reward for blocks.

    risesdk.api.blocks.getReward()

## Get supply of available Rise

Gets the total amount of Rise in circulation

    risesdk.api.blocks.getSupply()

## Get blockchain height

Gets the blockchain height of the client.

    risesdk.api.blocks.getHeight()

## Gets status of height, fee, milestone, blockreward and supply

Gets status of height, fee, milestone, blockreward and supply

    risesdk.api.blocks.getStatus()

## Get blockchain nethash

Gets the nethash of the blockchain on a client.

    risesdk.api.blocks.getNethash()

## Get blockchain milestone

Gets the milestone of the blockchain on a client.

    risesdk.api.blocks.getMilestone()
