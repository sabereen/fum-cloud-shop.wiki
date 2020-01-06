[Heartbeat](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#heartbeat)
<hr />
This is used to check if the service is up.
<br />


<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/heartbeat</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>no response</td>
        </tr>
    </tbody>
</table>


[Create profile](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#create-profile) 
<hr />
This is used to create and register a new profile and wallet.



<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>POST</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/profile</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "email":"A Valid email",
    "password":"A Valid password",
    "name":"optional name",
    "phoneNo":"optional phoneNo",
    "nationalCode":"optional nationalCode",
    "address":"optional address",
    "postalCode":"optional postalCode"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>201</strong> Created
                <p> </p>
<pre>
{
    "token": "GENERATED_TOKEN"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>409</strong> Email Already Exists
            </td>
        </tr>
    </tbody>
</table>



[Update profile](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#update-profile)
<hr /> 
This is used to update profile.


<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>PUT</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/profile</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "name":"required name",
    "phoneNo":"required phoneNo",
    "nationalCode":"required nationalCode",
    "address":"required address",
    "postalCode":"required postalCode"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
                <p> </p>
<pre>
{
    "name":"profile name",
    "phoneNo":"profile phoneNo",
    "nationalCode":"profile nationalCode",
    "address":"profile address",
    "postalCode":"profile postalCode"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token
                <br />
                <strong>404</strong> Email Not Found
            </td>
        </tr>
    </tbody>
</table>


[Get profile](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#get-profile)
<hr />
This is use to get profile.



<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/profile</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
                <p> </p>
<pre>
{
    "email":"profile email",
    "name":"profile name",
    "phoneNo":"profile phoneNo",
    "nationalCode":"profile nationalCode",
    "address":"profile address",
    "postalCode":"profile postalCode"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token
                <br />
                <strong>404</strong> Email Not Found
            </td>
        </tr>
    </tbody>
</table>



[Get wallet](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#get-wallet)
<hr />
This is used to get value of profile wallet.



<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/wallet</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
<pre>
{
    "value":"wallet value"
}
</pre>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
            </td>
        </tr>
    </tbody>
</table>



[New pay](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#new-pay)
<hr />
This is used to create a new payment from order and create new transaction and redirect to zarinpall. .



<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>POST</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/pay</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
<pre>
{
    "orderID":"orderID of order"
}
</pre></td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> redirect to zarinpall
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
            </td>
        </tr>
    </tbody>
</table>



[Get callback](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#get-callback)
<hr />
this is used to get callback of pay and need authority and transactionID query params.


<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/pay/callback?authority={{authority}}&transactionID={{transactionID}}</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
                <p> </p>
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>404</strong> transaction Not Found
            </td>
        </tr>
    </tbody>
</table>


[Get transactions](https://github.com/sabereen/fum-cloud-shop/wiki/API-Reference-V1#get-transactions)
<hr /> 
This is used to get list of transactions. 



<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>
                <strong>GET</strong>
            </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/account/transactions</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>
                <p> </p>
            </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
                 <p></p>
                 list of transactions
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>
                <strong>400</strong> Invalid Parameters
                <br />
                <strong>401</strong> Invalid Token / Not Authorized
                <br />
                <strong>404</strong>  Not Found
            </td>
        </tr>
    </tbody>
</table>



