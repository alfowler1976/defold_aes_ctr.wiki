So typical save function for serialising a lua table to storage would be....

	local function save_game_data(self, filename, seed)
		-- Serialize the data
		local data = sys.serialize(self.game_data_table)

		-- Compress the data 
		local compressed_data = zlib.deflate(data)

		-- Encrypt after compressing (compressing encrypted data yields poor results)
		local encrypted_data = aes_ctr.encrypt_using_seed(compressed_data, seed)

		-- Open file for saving	
		local file = io.open(filename, "wb")

		if file then
			file:write(encrypted_data)
			file:close()
			pprint("Save successful!")
       		return true
		else
			pprint("Save failed")
      	  	return false
		end
	end

and a load function would be something like

	local function load_game_data(self, filename, seed)
    		local data, error

   		-- Open file
		local file = io.open(filename, "rb")
	
    		if file then
			data = file:read("*a")
			file:close()
		else
			error = "Could not load file from disk at " .. filename
		end
	
		if not data then
			pprint(error)
			return false
		end

		-- Decrypt data
		local decrypted_data, err2 = aes_ctr.decrypt_using_seed(data, seed)
	
		if not decrypted_data then
			pprint(err2)
			return false
		end

		-- Inflate data
		local uncompressed_data = zlib.inflate(decrypted_data)

		-- Deserialise
		self.game_data_table = sys.deserialize(uncompressed_data)

    	-- ...
    	-- ...
    	-- ...
    	return true
	end