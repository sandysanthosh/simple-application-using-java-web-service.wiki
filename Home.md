# HelloWorld

`
package webservices;

import javax.jws.WebMethod;
import javax.jws.WebService;
import javax.jws.soap.SOAPBinding;
import javax.jws.soap.SOAPBinding.Style;

@WebService  
@SOAPBinding(style = Style.RPC)  
public interface HelloWorld {
	@WebMethod String getHelloWorld(String name);

}
`
## HelloWorldImpl

`
package webservices;

import javax.jws.WebService;

@WebService(endpointInterface = "com.webservices.HelloWorld")  
public class HelloWorldImpl implements HelloWorld {
	@Override
	public String getHelloWorld(String name)
	{
		return "hello"+ name;
	}

}
`

### Publisher


`package webservices;

import javax.xml.ws.Endpoint;

public class Publisher {
	public static void main(String[] args) {  
		Endpoint  ee = Endpoint.publish("http://localhost:8080/cal", new HelloWorldImpl());
		System.out.println(ee.isPublished());
	        }  

}
`