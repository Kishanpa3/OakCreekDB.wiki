## Rails Encrypted Credentials
To use encrypted credentials, you need a key. Without this encryption key, you won't be able to decrypt your credentials. It's safe to commit the encrypted file to your repository but you should never commit the encryption key.

The key, located on `config/master.key` is created when you run rails new. It's also added to `.gitignore` so it doesn't get committed to your repository.

The encrypted credentials are saved on `config/credentials.yml.enc`. Don't edit the file directly. To add credentials, run

`$ rails credentials:edit`

Your text editor will open an unencrypted version of your credentials. If you don't have EDITOR set, you can run `EDITOR=vi bin/rails credentials:edit` or use your favorite text editor.

After saving the file, the encrypted version will be saved to config/credentials.yml.enc.

[Source](https://www.engineyard.com/blog/rails-encrypted-credentials-on-rails-5.2)

## Credentials Contents
Paste in the following to the unencrypted version of your credentials:

```
# aws:
#   access_key_id: 123
#   secret_access_key: 345

# Used as the base secret for all MessageVerifiers in Rails, including the one protecting cookies.

# aws:
#   access_key_id: 123
#   secret_access_key: 345

# Used as the base secret for all MessageVerifiers in Rails, including the one protecting cookies.

development:
	secret_key_base: <%= ENV["SECRET_KEY_DEV"] %>


test:
	secret_key_base: <%= ENV["SECRET_KEY_TEST"] %>


production:
	secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
```