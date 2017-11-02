`chnetns` is an alias for `ip netns exec`. You need root privilege to use it. 

## Usage

 * `chnetns foo bar`: run `bar` in `foo` netns
 * `chnetns foo bash`: get a shell in `foo` netns
 * `chnetns foo sudo -u $(whoami) bar`: run `bar` in `foo` netns using current user