Layer Translator for Krita


Description

Layer Translator is a Krita plugin that uses AI to translate your layer names into the language you choose. It detects the original language, renames every layer, even inside groups, and never touches your artwork. Use a local model in Bionic for free, or bring your own API key for OpenAI, Claude, Gemini or OpenRouter. Great for quick file cleanup.


Install

1.  In Krita, go to Tools → Scripts → Import Python Plugin from File and pick layer_translator.zip.
2.  Restart Krita.
3.  If needed, enable it under Settings → Configure Krita → Python Plugin Manager, then restart again.
4.  Show the panel with Settings → Dockers → Layer Translator.


Use with Bionic (local)

1.  In Bionic, load a chat model.
2.  Turn Local API server on.
3.  In the panel, choose Bionic (local). Check that the address matches the Base URL shown in Bionic.
4.  Leave the API key blank. Type the model name, or leave it blank to use the first one listed.


Use with an online service

1.  Choose the service from the top menu. For Custom, enter its address.
2.  Paste your API key and type the exact model name.


Translate

1.  Open your file.
2.  Under Translate into, pick a language or type one.
3.  Click Translate layer names.
4.  Check the new names, then save.


Undo last rename restores the old names until you rename again or close Krita. Use this button rather than Ctrl+Z.


Good to know

• Online services receive your layer names and may charge for use.

• API keys are stored unencrypted in Krita’s settings.

• Translation quality depends on the model.


Troubleshooting

• Can’t reach the server: check that the API server is on and the address and port match.

• No models loaded: load a model in Bionic.

• Wrong number of names: try again, or use a larger model.
