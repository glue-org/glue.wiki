## glue-bot
- add the new standard to the `Canister` type and extend the signature of `create_guild` in `database.py`
- add the new standard to the signature of the `add` command in `project.py`
- add the `did` file and make sure you check ownership in `user_has_tokens` in `utils.py`
    - be aware of the return type of the and the method interface

## glue-server
- get copy of the canister did and create `ts` and `js` bindings using `didc` saving them in `utils/declarations`
    - create `index.js`, make sure you import the correct `idlFactory` and alter the source of the `ActorSubclass` import
- adapt `Guild` type in `database/schemas/Guild.ts` by adding new standard 
- add new standard to `services/auth/index.ts`, make sure you check how the standard delivers the holder status 

push `glue-server` and `glue-bot` to production