## Client-Side Security
LuaJIT is relatively easy to decompile, so storing keys directly in client-side code will make them easy to extract. The seed-based variants offer more protection because the key is generated internally—meaning it never appears in Lua. Even if an attacker discovers the seed, they would have to decompile and reverse-engineer the C++ code to obtain the key, which is significantly harder.

## Version 0.9.1 
This update introduces configurable salt values in your project settings, which are used for key generation in the new **[aes_ctr.encrypt_using_seed_v2](https://github.com/alfowler1976/defold_aes_ctr/wiki/API-Reference#aes_ctrencrypt_using_seed_v2data-seed)**, **[aes_ctr.decrypt_using_seed_v2](https://github.com/alfowler1976/defold_aes_ctr/wiki/API-Reference#aes_ctrdecrypt_using_seed_v2data-seed)** functions. This provides much more out-of-the-box customization for your game.


⚠️ Important: You should configure these values at the very beginning of your project and never change them. If you alter these settings after files have already been encrypted, the extension will generate a completely different key, making it impossible to open or decrypt your older save files.

## Customization
If you want even more protection, you can download the code and include it directly in your project rather than using it as a remote dependency. This allows you to customize internal elements, such as modifying the generate_key_from_seed function to create a completely unique implementation.

## Testing & Data Backups (Disclaimer) 
While this extension works perfectly well for my own project, it has not been exhaustively tested across every possible situation or environment. Always keep a backup of your raw, unencrypted data before running it through encryption functions, just in case you run into any unexpected issues