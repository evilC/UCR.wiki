#Overview
## Architecture  

UCR contains one or more Profiles, which contain one or more Plugins, which contain one or more GuiControls of various types:  
<table>
  <tr>
    <td align="center">
        UCR<br/>
        <table style="margin: 3px; border-color: red" border="4">
            <tr>
                <td align="center">
                    Profile<br/>
                    <table style="border: 10px solid black; margin: 3px">
                        <tr>
                            <td align="center">
                                Plugin<br/>
                                <table style="border: 10px solid black; margin: 3px">
                                    <tr>
                                        <td align="center">
                                            Standard GuiControl<br/>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td align="center">
                                            Binding GuiControl<br />
                                        </td>
                                    </tr>
                                </table>
                            </td>
                        </tr>
                    </table>
                </td>
            </tr>
        </table>
    </td>
  </tr>
</table>
![UCR Architecture](http://i.imgur.com/1eaJlcQ.png)