Package [i4Utils](package-summary.html)

Interface IDestructor
=====================

* * *

public interface IDestructor

*   Method Summary
    --------------
    
    All MethodsInstance MethodsAbstract MethodsDefault Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `int`
    
    `[addLinkNumber](#addLinkNumber())()`
    
    `int`
    
    `[decLinkNumber](#decLinkNumber())()`
    
    `int`
    
    `[getLinkNumber](#getLinkNumber())()`
    
    `default void`
    
    `[link](#link())()`
    
    `default void`
    
    `[onConstruct](#onConstruct())()`
    
    `default void`
    
    `[onDestruct](#onDestruct())()`
    
    `default void`
    
    `[unlink](#unlink())()`
    

*   Method Details
    --------------
    
    *   ### getLinkNumber
        
        int getLinkNumber()
        
    *   ### addLinkNumber
        
        int addLinkNumber()
        
    *   ### decLinkNumber
        
        int decLinkNumber()
        
    *   ### onConstruct
        
        default void onConstruct()
        
    *   ### onDestruct
        
        default void onDestruct()
        
    *   ### link
        
        default void link()
        
    *   ### unlink
        
        default void unlink()