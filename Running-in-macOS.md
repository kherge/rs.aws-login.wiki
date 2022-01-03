On more recent versions of macOS, Gatekeeper will block your attempt to run the application because it is not signed with an Apple Developer certificate. I have no intention of paying for the fee any time soon, so you can install the application using Cargo (`cargo install aws-login`), build the application from source (`cargo build --release`), or follow this guide:

<table>
  <thead>
    <tr>
      <th>Step</th>
      <th colspan="2">Instruction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th style="text-align:right">1</th>
      <td colspan="2">Run the application.</td>
    </tr>
    <tr>
      <th style="text-align:right;vertical-align:top">2</th>
      <td style="vertical-align:top">Click <strong>Cancel</strong> in this dialog.</td>
      <td><img src="https://raw.githubusercontent.com/kherge/rs.aws-login/main/assets/1.png"/></td>
    </tr>
    <tr>
      <th style="text-align:right;vertical-align:top">3</th>
      <td style="vertical-align:top">Go to <strong>System Preferences</strong>.</td>
      <td><img src="https://raw.githubusercontent.com/kherge/rs.aws-login/main/assets/2.png"/></td>
    </tr>
    <tr>
      <th style="text-align:right">4</th>
      <td colspan="2">Go to <strong>Security &amp; Privacy</strong>.</td>
    </tr>
    <tr>
      <th style="text-align:right;vertical-align:top">5</th>
      <td style="vertical-align:top"><p>You should see the following message:</p><blockquote><p>"aws-login" was blocked from use because it is not from an identified developer.</p></blockquote><p>Click <strong>Allow Anyway</strong>.</p></td>
      <td><img src="https://raw.githubusercontent.com/kherge/rs.aws-login/main/assets/3.png"/></td>
    </tr>
    <tr>
      <th style="text-align:right">6</th>
      <td colspan="2">Run the application again.</td>
    </tr>
    <tr>
      <th style="text-align:right;vertical-align:top">7</th>
      <td style="vertical-align:top">Click <strong>Open</strong> in this dialog.</td>
      <td><img src="https://raw.githubusercontent.com/kherge/rs.aws-login/main/assets/4.png"/></td>
    </tr>
    <tr>
      <th style="text-align:right">8</th>
      <td colspan="2">(Optional) Submit <a href="https://www.apple.com/feedback/macos.html">feedback to Apple</a> to support code signing for FOSS developers.</td>
    </tr>
  </tbody>
</table>

You only have to do this once per installation or update.