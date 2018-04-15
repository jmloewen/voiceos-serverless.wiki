# Short Cuts
## edit zsh file
`vim ~/.zshrc`

## /alias and add this line
`alias sdf='f(){ serverless deploy function --function $1; serverless logs -f $1 -t; };f'`

## To apply changes, don't forget to source ~/.zshrc or restart terminal.
`source ~/.zshrc`

## Now you can use this shortcut
`sdf onVoiceOsEntry`

 