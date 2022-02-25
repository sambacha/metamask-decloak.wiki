## validateSendState:

         1 + 2. State is invalid when either gas or amount or asset fields have errors
         3. State is invalid if asset type is a token and the token details
          are unknown.
         4. State is invalid if no recipient has been added
         5. State is invalid if the send state is uninitialized
         6. State is invalid if gas estimates are loading
         7. State is invalid if gasLimit is less than the minimumGasLimit
         8. State is invalid if the selected asset is a ERC721
         9. State is invalid if the recipient is a known contract address and the user has not acknowledged the recipient warning