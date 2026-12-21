# Apple Shortcuts authoring with Cherri and MCP

Cherri lets an operator write an Apple Shortcut as source code. A private MCP server exposes the compiler through OpenAI Secure MCP Tunnel. The compiler produces an unsigned file. The operator reviews and signs it on a Mac, then imports it with the native Shortcuts app. This workflow keeps authoring separate from access to the installed Shortcut library.

## Deployment

1. On a Mac, verify a [Cherri release](https://github.com/electrikmilk/cherri/releases) for the correct architecture against its published digest. Compile a harmless one-action fixture, sign it, and check the native import preview.
2. Run the compiler MCP service on the deployment host. Give it a dedicated internal network, no published port, a read-only root filesystem, and writable temporary storage. Keep the runtime tunnel credential out of the compiler container.
3. Expose a compile tool that accepts a filename and standalone Cherri source and returns an unsigned artifact as base64. Bound source size, output size, and build duration. Use a fresh temporary directory for each compilation and remove it after the request.
4. Create a dedicated [OpenAI Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels). Run the tunnel client with its own tunnel ID, a runtime credential with the required tunnel permissions, and the internal MCP endpoint. Store these values in the deployment's protected configuration.
5. Verify that the client retrieves its Platform registration, initializes against the intended MCP server, and reports ready. Install or select the custom app in ChatGPT and use that app to compile a harmless fixture. The client and tool listing are prerequisites for the application-level test.

## Author and import a shortcut

1. Ask the installed connector to compile a short workflow. A test can contain a single action:

   ```text
   alert("Shortcut compilation check", "Smoke Test")
   ```

2. Decode the result into a local .shortcut file. Inspect the action list and its parameters. In particular, check device or app references on the intended Apple device.
3. Sign the reviewed file on macOS:

   ```sh
   plutil -lint 'Smoke Test_unsigned.shortcut'
   /usr/bin/shortcuts sign --mode people-who-know-me \
     --input 'Smoke Test_unsigned.shortcut' \
     --output 'Smoke Test.shortcut'
   ```

4. Import the signed file in the native Shortcuts app, review the preview, and add it. Check the imported entry with `/usr/bin/shortcuts list --show-identifiers`. Run the fixture on the intended device before relying on its actions. [Apple's import guide](https://support.apple.com/guide/shortcuts-mac/apd02bffbaac/mac)
5. When replacing a shortcut, verify the imported identity and update or check its automation consumers before removing the previous entry. Personal automations on another device need their own inspection.

The reference deployment validated a local Cherri build, native signing and import, MCP compilation inside the private container network, and an end-to-end compile through the ChatGPT connector. No existing shortcut was edited during the trial. Successful authoring does not establish that a HomePod can run a personal shortcut reliably.

For rollback, stop the dedicated tunnel client to remove remote access. The compiler and tunnel are separate from existing home-control connectors. Keep the deployment source and protected configuration recoverable under the [data policy](data-policy.md).
