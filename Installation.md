You can use this extension in your own project by adding this project as a [Defold library dependency](https://defold.com/manuals/libraries/#setting-up-library-dependencies).

Open your game.project file, select Project and add a Dependencies field:

https://github.com/alfowler1976/defold_aes_ctr/archive/refs/tags/v0.9.1.zip


## New settings for v0.9.1.

This introduces two new functions:
* [aes_ctr.encrypt_using_seed_v2](https://github.com/alfowler1976/defold_aes_ctr/wiki/API-Reference#aes_ctrencrypt_using_seed_v2data-seed)
* [aes_ctr.decrypt_using_seed_v2](https://github.com/alfowler1976/defold_aes_ctr/wiki/API-Reference#aes_ctrdecrypt_using_seed_v2data-seed)

These use settings from the game project settings to help generate a key.  This provides a little more customisation.

These should changed from the defaults at the** START**. Changing these after files/strings have been encoded will break all previously encoded files

<img width="827" height="511" alt="image" src="https://github.com/user-attachments/assets/eb7e0418-fc60-4557-9559-734c97fba898" />
